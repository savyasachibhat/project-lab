# Tiffin Express (Microservices)

A tiffin ordering system built as 4 independent .NET microservices (Menu, Order, Kitchen,
Payment) behind a YARP API Gateway, communicating via sync HTTP and async RabbitMQ events, with
distributed tracing (Serilog + OpenTelemetry), resilience (Polly), and a live Angular dashboard.

**Stack:** ASP.NET Core 10 (×4 services), YARP gateway, RabbitMQ, Angular, Serilog/OpenTelemetry

**Repo:** https://github.com/savyasachibhat/microservices

![screenshot](screenshot.png)

**Gap in this environment:** no RabbitMQ broker and no Docker are available here, so the full
5-process stack (gateway + 4 services + RabbitMQ + Angular dashboard via `docker-compose.yml`)
couldn't be brought up together. What's confirmed genuinely live: `MenuService` running
standalone on its own port with its own Swagger surface (screenshot above) — each of the other 3
services follows the identical pattern. The inter-service HTTP calls, async event fan-out, and
distributed tracing need the full stack (or at least RabbitMQ) running together to demo live.
