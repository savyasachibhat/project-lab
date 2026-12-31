# Inventory AI

Reuses the API portfolio's Inventory API as the base and adds Claude-powered natural-language
product search (structured output → typed filters), an AI-generated low-stock summary, and AI
product categorization constrained to real DB category names.

**Stack:** ASP.NET Core 10, SQL Server (EF Core, auto-migrated), Anthropic Claude

**Repo:** https://github.com/savyasachibhat/ai-inventory

![screenshot](screenshot.png)

**Note on how this screenshot was captured:** no real Anthropic API key was configured for this
capture, on purpose — the goal was to confirm the API surface without spending real API credits.
The three `/api/v1/ai/*` endpoints are visible and the original CRUD endpoints work without a key;
only the new AI endpoints themselves need `Anthropic:ApiKey` set to actually call Claude.
