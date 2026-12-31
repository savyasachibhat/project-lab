# Serverless Order Events (in progress)

Intended as a serverless (AWS Lambda-style) rework of the RabbitMQ order-events pipeline for the
cloud portfolio.

**Honest status, not polished over:** as it currently stands this is an unconverted copy of
`api projects/06-order-events` — same RabbitMQ/SQL Server architecture, no SAM/CDK/Lambda files
anywhere in the repo. The project's own README "Next steps (not yet done)" section is empty,
confirming the serverless conversion itself was never started.

**Stack (current, pre-conversion):** ASP.NET Core 10, RabbitMQ, SQL Server

**Repo:** https://github.com/savyasachibhat/cloud-serverless-order-events

![screenshot](screenshot.png)

**Gaps in this environment:** (1) no RabbitMQ broker available, same as `06-order-events` — API
starts and logs a clear warning rather than crashing; (2) no serverless tooling (AWS SAM CLI,
CDK) exists here to even begin the Lambda conversion, so that work is entirely unstarted rather
than blocked mid-way.
