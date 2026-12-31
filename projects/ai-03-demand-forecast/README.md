# Demand Forecast API

An ASP.NET Core API wrapping an ML.NET regression model (SDCA), trained at startup on a synthetic
300-row seed dataset, that predicts monthly units sold given category, price, month, and festive-
season flag. The one AI-portfolio milestone with no external API/LLM involved at all — no asterisks.

**Stack:** ASP.NET Core, ML.NET (SDCA regression)

**Repo:** https://github.com/savyasachibhat/ai-demand-forecast

![screenshot](screenshot.png)

*(The API itself only exposes a raw OpenAPI JSON document — no Swagger/Scalar UI is wired up — so
this screenshot is a small custom HTML page built just for this capture, showing a real request
and the real response (`138.04` predicted units) returned by the live running model. Not a
built-in part of the project.)*
