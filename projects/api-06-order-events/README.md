# Order Events (RabbitMQ Pub/Sub)

An order processing pipeline demonstrating one event fanning out to three independent consumers,
delayed retries via TTL/dead-letter-exchange tricks, and a real dead-letter queue.

**Stack:** ASP.NET Core 10, RabbitMQ, SQL Server (EF Core, auto-migrated)

**Repo:** https://github.com/savyasachibhat/event-queues

![screenshot](screenshot.png)

**Gap in this environment:** no RabbitMQ broker is available here (no native install, no Docker).
The API is built to start without it — confirmed in the startup logs, which log a clear warning
and continue rather than crash or retry-loop — so the Swagger surface above is genuinely live;
placing an order would fail until a broker is reachable. The pub/sub fan-out, retry, and
dead-letter-queue behavior need a real RabbitMQ instance to demo live.
