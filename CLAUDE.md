# Trail Conditions ("rideable")

Free public MTB trail-conditions site for Salt Lake, Utah and Wasatch counties. The target is $0 a month: one Cloudflare Worker, `rideable`, serves the site and the API, with D1 and a cron. It's live at https://rideable.srafada.workers.dev.

- The spec, including dated founder decisions, is `docs/projects/trail-conditions/spec.md`. `README.md` has the commands and the production deploy steps.
- Changes ship through the ship plugin (`.ship/config.yml`). Tickets come from the conversation; there's no tracker.

## Rules

- **The repo is public.** Never commit keys or private data. Build keys live in `apps/web/.env.production.local` (gitignored). Git history was rewritten once already to purge an `.env.production`.
- **Production is Spencer's.** He runs production deploys (`pnpm prod:deploy`, then `pnpm prod:fill-scores <url>`) and admin merges, because auto mode blocks Claude from both. Give him the command.
- Run Wrangler only with `--local`. Never pass `--remote` unless he asks.
- Founder decisions in the spec are settled. Don't reopen them: USGS 10 m elevations, the trail CSV as-is, a 3-hour score refresh, −20 confidence per disagreeing report (uncapped), a strict `>` on the 0.1 in rain threshold, strict-majority tuning, the 10:00 UTC cron, and 30-day retention for reports and score history.
