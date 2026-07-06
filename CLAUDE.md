# jarvis-worker — CLAUDE.md

The agent worker for **Jarvis**, MOV's marketing operations OS. The dashboard (separate repo: `iamspyrou/mov-operations-hub`, built in Lovable, two-way GitHub sync — do not modify that repo from here) is the face; this repo is the brain. Officers here read and write the same Lovable Cloud (Supabase) database the dashboard renders.

## Mission
Automate the work of account managers for digital/social marketing clients: content curation, copywriting, publishing, PPC reporting, corrections triage, and engagement nurturing — with a human approving anything client-facing.

## Architecture
- **Runtime**: Node.js + TypeScript, Claude Agent SDK. Runs locally (sandbox phase) via CLI commands; later on a small VPS with cron. No always-on LLM loops — every run is triggered (cron / event / manual), does its job, logs, exits.
- **Officers** (each a role/prompt + toolset, invoked by an orchestrator):
  - **Chief Officer** — triages corrections, translates client goals into targets, delegates, writes checklists for humans. Reads `client_bible` (tone_of_voice, aesthetics, dos, donts, targets, goals_raw) as grounding context on every run.
  - **Content Officer** — syncs Dropbox, classifies media (dimensions → aspect_label), curates (`content_items.status`: dropped→curated/rejected), plans grid order (`grid_position`).
  - **Copy Officer** — captions/hashtags per client TOV, nurture comment drafts. Never publishes; writes drafts to DB.
  - **PPC Officer** — pulls Meta ads data into `campaigns` + `campaign_metrics`, computes derived metrics, flags anomalies (budget fragmentation, learning-phase waste, audience overlap), drafts `monthly_reports`.
- **Human-in-the-loop rails (non-negotiable)**:
  - Publishing: Blotato **draft mode only** until `JARVIS_LIVE_PUBLISH=true`.
  - Nurture: officers only fill `nurture_queue`; humans approve-and-engage in the dashboard. Respect `nurture_settings` throttles and location_filter.
  - Spend: worker READS ad data; it never creates/modifies/pauses campaigns in v1.
  - Every run inserts an `agent_runs` row (agent, client_id, trigger, timestamps, status, tokens_used, cost_usd, outcome, error). Chief's rejections/corrections of officer output go to `interventions`.

## Database (Lovable Cloud / Supabase — live schema)
Connect with `SUPABASE_URL` + `SUPABASE_SERVICE_ROLE_KEY` (from Lovable project → Cloud settings). Plain Postgres; keep it portable — no vendor-specific features.

- `clients`: id, name, slug, access_code, active, created_at
- `client_bible`: id, client_id, tone_of_voice, aesthetics, dos, donts, targets jsonb, monthly_ad_cap (deprecated in UI), media_fee_pct, updated_at, social_accounts jsonb, api_status jsonb, ad_funds_total (MONTHLY budget), goals_raw
- `content_items`: id, client_id, storage_path, thumbnail_url, file_type, title, status (dropped/curated/rejected/used), curator_notes, grid_position, created_at, media_type (static/carousel/video/story), carousel_group_id, duration_seconds, width, height, aspect_label, source (upload/dropbox), source_path
- `diary_entries`: id, client_id, content_item_id, scheduled_date, scheduled_time, platform, placement, format (feed/story/reel), caption, hashtags, execution_plan, is_boosted, expected_result, actual_result, roi_notes, status (draft/pending_approval/approved/published/reported), published_at, created_at
- `corrections`: id, diary_entry_id (null = general comment), client_id, submitted_by, note, status (new/triaged/auto_fixed/needs_human/resolved), chief_analysis, resolution, created_at, resolved_at
- `campaigns`: id, client_id, external_id (Meta campaign id), name, description, objective, platform, micro_platforms[], location, age_range, interests, lifetime_budget, start_date, end_date, created_at
- `campaign_metrics`: id, campaign_id, snapshot_date, impressions, reach, objective_results, clicks, spend, cpm, cpc, ctr, frequency, cost_per_result, created_at
- `monthly_reports`: id, client_id, month, total_spend, media_fee, summary, report_url, status
- `nurture_settings`: id, client_id, enabled, max_comments_per_hour, max_likes_per_hour, active_days[], window_start, window_end, location_filter
- `nurture_queue`: id, client_id, source_platform, source_url, source_username, source_location, discovered_via, action_type (comment/like/both), draft_comment, status (pending/approved/engaged/skipped), engaged_at
- `agent_runs`, `interventions`, `chief_chat` (role user/assistant, message), `app_users` (soft auth — never touch passwords from worker code)

Pilot client: slug `power-health`. Its `client_bible.api_status.dropbox.shared_link` holds the Dropbox shared-folder link (mode: thumbnails_only).

## Integrations
- **Anthropic**: `ANTHROPIC_API_KEY`. Log token usage + cost into `agent_runs` per run. Default to the smallest model that does the job; reserve larger models for Chief-level reasoning.
- **Blotato** (publishing wrapper — covers FB/IG/TikTok, replaces Meta/TikTok posting app reviews): `BLOTATO_API_KEY` header `blotato-api-key`. Also exposes an MCP at https://mcp.blotato.com/mcp. Flow: list accounts → find client's page/account ids → create post (DRAFT mode) from approved `diary_entries` at scheduled_date+scheduled_time. On success, advance entry status and set published_at when actually published.
- **Dropbox**: create a scoped Dropbox app; `DROPBOX_APP_KEY/SECRET/REFRESH_TOKEN`. Sync job lists the shared folder, pulls **thumbnails only** (Dropbox thumbnail endpoint) into `content_items` (source='dropbox', source_path, width/height → aspect_label: 9:16 Story / 4:5 Portrait / 1:1 Square / 16:9 Landscape). Never download full files in v1.
- **Meta Marketing API**: `META_ACCESS_TOKEN` (system-user token under MOV Business Manager — long-lived; dev-tier access is sufficient for own-managed ad accounts in sandbox), `META_AD_ACCOUNT_ID`. Pull campaigns + insights → upsert `campaigns` (match on external_id) + append `campaign_metrics` snapshots. Read-only.

## Secrets
All keys live in `.env` (gitignored) locally, later in VPS env / secret store. NEVER write secrets to the database, logs, or code. `client_bible.api_status` holds non-secret metadata only (statuses, account ids, links).

## Jobs (build in this order)
1. `sync:dropbox <client-slug>` — Dropbox → content_items (thumbnails only, dedupe on source_path).
2. `officer:content <client-slug>` — classify/curate new dropped items, propose grid_position, log run.
3. `pull:meta <client-slug>` — ads → campaigns + campaign_metrics (idempotent upserts).
4. `publish:diary <client-slug>` — approved entries → Blotato drafts; respect draft-mode flag.
5. `officer:chief triage <client-slug>` — new corrections → chief_analysis + status (auto_fixed vs needs_human) + human checklist appended to chief_chat.
6. `officer:ppc report <client-slug> <month>` — metrics → analysis → monthly_reports draft (efficiency vs benchmark, audience-asset growth, consolidation recommendations).
7. `officer:copy nurture <client-slug>` — (later) hashtag/mention discovery → nurture_queue drafts, honoring nurture_settings.

## Conventions
- One CLI entry (`pnpm jarvis <job> <args>`); every job wraps in agent_runs logging with try/catch → status failed + error.
- Idempotency everywhere: re-running a job must not duplicate rows (upsert on natural keys: source_path, external_id, campaign_id+snapshot_date).
- Officer prompts live in `/prompts/*.md`, versioned in git, and always interpolate the client's bible.
- Keep modules small; no framework beyond what's needed. Prefer boring code.
