# Report Jobs (Background Processing)

A report generator demonstrating fire-and-forget, recurring, and scheduled background jobs via
Hangfire, controlled retry/failure simulation, a real ETL pipeline with window-function SQL, and
proven transaction isolation levels. Angular dashboard included for requesting reports and
watching job status live.

**Stack:** ASP.NET Core 10, Hangfire, SQL Server, Angular

**Repo:** https://github.com/savyasachibhat/background-job

![screenshot](screenshot.png)

*(Report history table shows real recurring-job output — a daily auto-generated report and a
manually requested one with a simulated-then-recovered failure, attempt count 2.)*
