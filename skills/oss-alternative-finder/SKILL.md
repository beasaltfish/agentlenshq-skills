---
name: oss-alternative-finder
description: Discover and vet open-source AI alternatives for a commercial product, SaaS tool, or workflow using AgentLensHQ semantic search plus free health checks.
---

# OSS Alternative Finder

Use `agentlenshq-api` rules. This workflow uses **1 metered `search` call (100 credits)** when candidates aren't already known, then verifies every candidate for free.

## Workflow

1. If the user asks for an open-source alternative to a tool or use case (and you need discovery), run **one** `search` call with a descriptive natural-language query and `limit: 12` (so you don't pay twice).
   - If the user already named candidate repos, skip `search` and go straight to step 2.
2. For the top 4–6 promising candidates, call `get_project` (free) to verify:
   - License compatibility
   - `stars`, `stars_per_day`, and recent `pushed_at`
   - Summary & `explainer_md` fit for the user's requirements
   - `signals` (whether frontier labs or credible engineering posts cite it)
3. Optionally check `project_observations` (`tag: "archived"` / `"no_push"`) to warn about stale or archived repos.

## Output Format

- Shortlist table: Repo (with `url` & `github_url`), License, Stars, Stars/day, Last push, Best fit.
- Brief recommendation (top pick, runner-up, and any risks/caveats).
