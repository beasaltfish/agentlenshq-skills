---
name: oss-landscape-comparison
description: Build a side-by-side comparison matrix across 2–6 AI GitHub repositories using free AgentLensHQ project details and signal resonance.
---

# OSS Landscape Comparison

Use `agentlenshq-api` rules. Everything in this workflow is **free (0 credits)** when repos are already named. (If the user asks to discover candidates from scratch, make at most **one** `search` call with `limit: 12` first.)

## Workflow

1. Call `get_project` for each candidate repository (in parallel when possible) using `repo` (`owner/repo`) or `id`.
2. Call `signal_resonance` (single-project mode, `days: 90`) for each candidate to measure external lab mindshare.
3. Synthesize factual differences without inventing benchmarks or metrics missing from the payload.

## Output Format

- **Comparison Matrix** (table with rows for Repo/links, Domain & tags, Language, License, Stars, Stars/day, Last push, Lab signals, Primary strength, Notable caveat).
- **Decision Guide**: Concise "Choose X if… / Choose Y if…" recommendations.
