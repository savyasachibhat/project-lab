# URL Shortener (Cache-Aside Caching)

A URL shortener demonstrating the cache-aside pattern, cache invalidation on writes, negative
caching, and measured caching benchmarks (sequential vs concurrent lookups).

**Stack:** ASP.NET Core 10, SQL Server (EF Core, auto-migrated), Redis

**Repo:** https://github.com/savyasachibhat/url-shortener-caching

![screenshot](screenshot.png)

**Gap in this environment:** no Redis-compatible server is available here (no Memurai, no
Docker), so the live cache-hit/cache-miss benchmark couldn't be re-run. The app is built to start
without Redis and fall through to the database (confirmed in the startup logs — no crash, no
retry storm), so the screenshot above and all CRUD endpoints are genuinely live; only the caching
benchmark numbers in the README are from the original dev-machine run, not reproduced here.
