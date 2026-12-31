# AetherQuant Site — Agent Deployment Guardrails

- **Hosting:** Vercel project `aetherquant-site` (`prj_0jSZcynFTzmigAWYOb6fuGMiwSAU`, team `svg-campus-projects` / `team_daihfzsa4Mt0MftutQWWVrHt`), `rootDirectory: "/"`.
- **Standalone Repo & Submodule Sync:** This repository (`SVG-campus/aetherquant-site`, branch `main`) is mounted as a Git submodule at `ventures/aetherquant-site` inside `SVG-campus/automated-businesses`. After committing and pushing changes here, remember to bump the submodule pointer in `automated-businesses` separately if keeping both in sync.
- **Deployments:** Vercel is not auto-deployed on push unless webhook-linked; trigger production deploy via Vercel MCP `create_deployment` (`withLatestCommit: true`) or `vercel --prod` from **this repo's root** (`/`).
- **Post-Deploy Verification:** Always confirm `https://aetherquant.cloud/` returns `HTTP 200`, `AW_PROJECT_SLUG = 'aetherquant'`, no duplicate `track('scroll_depth'` beacons, and `is_webdriver` present. Verify raw UTF-8 bytes directly (do not trust MCP HTML wrapper text decoding like `âœ“`/`Â©` without checking live response bytes + `charset=utf-8`).
- **Dirty File Caution:** Preserve unrelated local edits (e.g., `compile_seo.py`) unless explicitly asked to modify them.
