---
name: ai-oss-trend-radar
description: Generate a concise AI open-source trend briefing covering top rising GitHub repos, topic-board movers, newly created breakout projects, and step-jump anomalies using free AgentLensHQ tools.
---

# AI OSS Trend Radar

Use `agentlenshq-api` rules (prefer Remote MCP, fallback to `curl`, 0 credits total).

## Workflow

1. Fetch overall growth leaderboard via `trending_projects` (`period: "7d"`, `sort: "stars_per_day"`, `limit: 15`; optionally filter by user's `domain` and `size`).
2. Fetch `topic_boards` (`window: "7d"` or `"1d"`) to surface momentum within curated AI tracks.
3. Fetch `new_projects` (`sort: "pace"`, `limit: 10`) to catch newly created breakout repositories.
4. Fetch `project_observations` (`tag: "step"`, `limit: 10`) to highlight sudden step-function star jumps.
5. For the top 2–3 most interesting repos, optionally call `get_project` to add context on what they actually do and recent lab signals.

## Output Format

- **Headline**: 1–2 sentences summarizing where momentum is concentrated.
- **Top Rising** (table: repo + link, domain, stars, stars/day, 1-line summary).
- **Topic Highlights**: 2–4 themes showing cluster momentum.
- **New & Breakout**: youngest high-pace repos worth watching.
- **Anomalies (`step`)**: sudden jumps and a note on whether they look organic or hype-driven.
