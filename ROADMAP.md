# Project Lab — Portfolio Showcase Roadmap

**Status: complete.** All 23 projects below have a real screenshot and a short README under
`projects/<slug>/`, and `index.html` at the root is a static GitHub Pages gallery linking out to
each project's own GitHub repo.

This repo is the "everything else" showcase for the portfolio. The 4 flagship projects
(SaaS platform, Knowledge Agent, Realtime Chat, Design System) already have their own live
deploy + independent repos under `flagships/` and are **not** repeated here. This repo covers the
other 23 projects across all four portfolio legs (api / ui / cloud / ai) that were *not* used as a
flagship's source project.

One resume link → this gallery page → each card links to the project's real repo.

## Status legend

- ✅ Done — screenshot captured, README written, app genuinely ran in this environment
- ⚠️ Partial — app ran, but a specific feature couldn't be exercised live (missing tool, noted why)

## Projects

### API leg (`api projects/`)

| # | Project | Status | Notes |
|---|---------|--------|-------|
| 1 | 01-auth-rbac | ✅ Done | Swagger screenshot, full CRUD/auth surface live |
| 2 | 01b-abac-policy-engine | ✅ Done | Swagger screenshot, full policy/authorize surface live |
| 3 | 02-inventory-api | ✅ Done | Swagger screenshot, v1/v2 versioning visible |
| 4 | 03-db-design-optimization | ✅ Done | Swagger screenshot, full CRUD surface live |
| 5 | 04-url-shortener-caching | ⚠️ Partial | App starts and all CRUD endpoints work; no Redis here (Memurai/Docker unavailable) so the live cache-hit benchmark couldn't be re-run — confirmed in startup logs the app falls through to DB gracefully, no crash |
| 6 | 05-report-jobs | ✅ Done | Angular dashboard screenshot with real Hangfire job history |
| 7 | 06-order-events | ⚠️ Partial | App starts and logs a clear warning without RabbitMQ (native/Docker unavailable); Swagger surface live, but the pub/sub fan-out/retry/DLQ demo needs a real broker |
| 8 | 08-payments-webhooks | ⚠️ Partial | Shop UI + backend fully live (screenshot shows real catalog/checkout form); no real Stripe test keys or Stripe CLI here, so the checkout → webhook round trip wasn't exercised |
| 9 | 09-rate-limited-api | ⚠️ Partial | Swagger screenshot, full CRUD/search live; no Redis here so the tiered rate-limit demo wasn't re-run |
| 10 | 10-microservices | ⚠️ Partial | `MenuService` run standalone with its own live Swagger (screenshot); the other 3 services follow the same pattern. No RabbitMQ/Docker here, so the full 5-process gateway+services+broker+dashboard stack wasn't brought up together |

### UI leg (`ui projects/`)

| # | Project | Status | Notes |
|---|---------|--------|-------|
| 1 | 02-admin-portal-rbac | ✅ Done | Logged in as Admin, screenshot shows RBAC sidebar live |
| 2 | 03-onboarding-wizard | ✅ Done | 5-step wizard progress bar visible |
| 3 | 04-cart-state-management | ✅ Done | Indian Bazaar catalog, real seed data |
| 4 | 05-inventory-dashboard | ✅ Done | Live table with infinite scroll, backend+frontend both running |
| 5 | 06-analytics-dashboard | ⚠️ Partial | KPIs/filters/table all live and real; the two Chart.js canvases render blank specifically in headless screenshot capture (known Chart.js + headless Chromium quirk, not an app bug) |
| 6 | 07-live-order-tracker | ✅ Done | Two real orders placed live during capture, showing server-side auto-progression in one frame |
| 7 | 08-performance-optimization | ✅ Done | Optimized view screenshot shows real on-page render timer (9.3ms for 10k rows) |
| 8 | 09-accessible-responsive-theming | ✅ Done | Mobile-viewport screenshot shows responsive hamburger menu + dark mode toggle live |

### Cloud leg (`cloud projects/`)

| # | Project | Status | Notes |
|---|---------|--------|-------|
| 1 | 01-report-jobs | ⚠️ Partial | App itself (backend+Angular dashboard) runs genuinely here; Docker/K8s/Azure pieces (multi-stage images, manifests, Bicep/Terraform) were authored and validated offline only — no Docker/az CLI/cluster in this environment, same constraint as all 4 flagships |
| 2 | serverless-order-events | ⚠️ Partial | Honest finding: this is **not actually serverless yet** — its backend is a verbatim copy of `api projects/06-order-events`, and the project's own README confirms the Lambda/serverless conversion was never started. Swagger surface runs live; no RabbitMQ here either |

### AI leg (`ai projects/`)

| # | Project | Status | Notes |
|---|---------|--------|-------|
| 1 | 02-inventory-ai | ✅ Done | Swagger screenshot shows the 3 new AI endpoints; captured with **no Anthropic key configured on purpose** — zero API credits spent, original CRUD endpoints confirmed working without a key |
| 2 | 03-demand-forecast | ✅ Done | No external deps at all. API has no Swagger/Scalar UI (raw OpenAPI only), so a small custom HTML page was built just for this capture, showing a real request and the real model response (138.04 predicted units) |
| 3 | 04-llm-provider-playground | ✅ Done | Same no-UI situation as above — custom HTML page shows the real `/api/providers` response (`["groq","gemini","anthropic"]`); **no live chat/stream call was made against any provider**, to avoid spending real API credits on a screenshot |

## Known gaps in this dev environment (confirmed, not guessed)

These tools are **not installed/available** on this machine. Every ⚠️ Partial row above traces
back to one of these. Fix at home:

- **Docker** — not available. Blocks: `04-url-shortener-caching`'s Docker-Redis option,
  `06-order-events`'/`10-microservices`'/`serverless-order-events`'s Docker-RabbitMQ option,
  `10-microservices`' and cloud `01-report-jobs`'s `docker-compose.yml` / container image builds.
- **RabbitMQ** (native or Docker) — not available. Blocks the live pub/sub demo in `06-order-events`,
  `10-microservices`, and `serverless-order-events`. These apps are built to start without it
  (resilience-by-design, confirmed in startup logs — clear warning, no crash, no retry storm) —
  the API still comes up, but the actual message flow can't be demoed live here.
- **Redis-compatible server** (Memurai/Docker) — not available. Blocks the live cache-hit demo in
  `04-url-shortener-caching` and the live tiered-rate-limit demo in `09-rate-limited-api`. Same
  resilience-by-design pattern — API still starts, falls through to DB / skips limiting.
- **Stripe CLI + real Stripe test keys** — not available. Blocks the full webhook round-trip in
  `08-payments-webhooks`; the shop UI and backend still run and screenshot fine.
- **`az` CLI / Azure account / Kubernetes cluster** — not available (same constraint as all 4
  flagships). Blocks real deployment verification for cloud `01-report-jobs`'s Bicep/Terraform/K8s
  manifests — those were authored and validated offline only (same pattern documented in each
  flagship's own DEPLOY.md).

## Cost-consciousness (AI leg)

Per standing instruction, no meaningful Anthropic/Groq/Gemini API credits were spent capturing
screenshots. `ai-02-inventory-ai` and `ai-04-llm-provider-playground` were both screenshotted
without invoking their AI endpoints — only free/non-AI endpoints (Swagger, `/api/providers`) were
hit live.

## Non-obvious finding from reconnaissance

`cloud projects/serverless-order-events` is not actually serverless — its backend folder is a
verbatim copy of `api projects/06-order-events` (same RabbitMQ/SQL Server architecture), and its
own README's "Next steps (not yet done)" section is empty, confirming the Lambda/serverless
conversion was never started. Documented here rather than silently treated as done.

## Done

- [x] Captured screenshots/READMEs for all 23 projects above
- [x] Built `index.html` gallery page (GitHub Pages — card grid, legend for partial/full status)
- [x] Confirmed all 23 projects have a working GitHub remote already configured (verified via
      `git remote -v` in each repo — the two cloud-leg projects initially suspected of having no
      remote both already do: `ai-inventory` and `cloud-serverless-order-events`)

## Still to do (yours — personal laptop)

- [ ] Finish the gaps listed above once Docker/RabbitMQ/Redis/Stripe/Azure tooling is available
- [ ] `git init` this `project lab` repo, commit, create a GitHub repo, enable GitHub Pages
      (Settings → Pages → serve from root of `main`), and push — not done here per the standing
      "you push everything yourself" convention
- [ ] Add the gallery link to your resume
