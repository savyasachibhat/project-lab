# Public Recipes API (Rate Limiting)

A public-facing "Indian Recipes" API demonstrating API-key auth with tiered Redis-backed rate
limiting, input sanitization against XSS, a locked-down CORS policy, and baseline security
headers — mapped explicitly to OWASP API Top 10 categories. Backend-only by design.

**Stack:** ASP.NET Core, SQL Server (EF Core, auto-migrated/seeded), Redis

**Repo:** https://github.com/savyasachibhat/rate-limited-api

![screenshot](screenshot.png)

**Gap in this environment:** no Redis-compatible server is available here, so the live tiered
rate-limit demo (free vs paid tier throttling) couldn't be re-run. The API still starts and all
CRUD/search endpoints are genuinely live in the screenshot above; only the Redis-backed limiter
itself needs a broker to demo.
