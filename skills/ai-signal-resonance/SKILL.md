---
name: ai-signal-resonance
description: Summarize which open-source AI projects are being cited across official AI lab blogs and research posts using AgentLensHQ signal resonance — 0 credits.
---

# AI Signal Resonance Briefing

Use `agentlenshq-api` rules. Everything in this workflow is **free (0 credits)**.

## Workflow

1. Call `signal_resonance` in leaderboard mode:
   - Default to `days: 90`, `scope: "cross"` (cited by ≥2 distinct sources) first to surface the strongest cross-lab consensus.
   - If the user wants broader coverage or few results appear, call again with `scope: "multi"` (≥2 signals) or `scope: "all"`.
2. For the top 3–5 repos, call `signal_resonance` in single-project mode (`repo_id` or `repo`, `limit: 10`) to pull the actual lab articles citing them.

## Output Format

- **Window & Scope**: e.g., trailing 90 days, cross-source resonance.
- **Resonance Leaderboard** (table: repo + links, signal count, source count, sources, stars/day, latest signal title & URL).
- **Key Takeaways**: 2–4 bullets explaining *why* labs are converging around these repos.
