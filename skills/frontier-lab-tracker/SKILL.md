---
name: frontier-lab-tracker
description: Track recent open-source releases, velocity leaders, and official blog signals from curated frontier AI labs (Anthropic, OpenAI, DeepMind, DeepSeek, Qwen, vLLM, Hugging Face, Mistral, Ollama, xAI, Cohere, etc.) — 0 credits.
---

# Frontier Lab Tracker

Use `agentlenshq-api` rules. Everything in this workflow is **free (0 credits)**.

## Workflow

1. If the user asks for an overview across labs, call `frontier_orgs` with no `slug` (`preview_limit: 4`).
2. If the user names specific lab(s), call `frontier_orgs` with `slug` and the most relevant `sort`:
   - `velocity` for fastest-rising repos
   - `newest` for latest releases
   - `stars` for flagship repositories
3. Optionally call `get_project` on 1–2 notable new or fast-rising repos to add depth.

## Output Format

- **Org Summary**: Repo count, total stars, signal count.
- **Standout Repos** (table: repo + links, stars, stars/day, created/pushed dates, signal count).
- **Recent Lab Signals**: Bullet list of official posts with dates and URLs.
