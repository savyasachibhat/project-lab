# LLM Provider Playground

A side-by-side playground comparing multiple LLM providers (Groq, Gemini, Anthropic) behind one
shared `ILlmChatProvider` interface, with chat and streaming endpoints per provider to surface
real differences in request shape, auth, and streaming granularity. Each provider degrades/self-
skips independently if its key is missing.

**Stack:** ASP.NET Core, Groq / Gemini / Anthropic SDKs

**Repo:** https://github.com/savyasachibhat/ai-llm-playground

![screenshot](screenshot.png)

*(No Swagger/Scalar UI is wired up — just a raw OpenAPI JSON document — so this screenshot is a
small custom HTML page built just for this capture. The endpoint list and the `/api/providers`
response (`["groq","gemini","anthropic"]`) are real and live; no actual chat/stream call was made
against any provider, to avoid spending real API credits just for a screenshot.)*
