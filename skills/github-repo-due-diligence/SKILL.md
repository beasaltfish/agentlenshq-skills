---
name: github-repo-due-diligence
description: Run a structured due-diligence report on a single AI GitHub repository (owner/repo, ghp:owner/repo, or numeric repo_id) covering activity, star trajectory, anomaly flags, and official lab signals — 0 credits.
---

# GitHub Repo Due Diligence

Use `agentlenshq-api` rules. Everything in this workflow is **free (0 credits)**.

## Workflow

1. Call `get_project` with `repo` (`owner/repo` or `ghp:owner/repo`) or `id` (numeric `repo_id`). Note if `redirected_from` is returned (repo was renamed).
2. Call `signal_resonance` with the same `repo` or `repo_id` (`days: 90`, `limit: 15`) to check whether official AI labs cite this repo and how frequently.
3. Check `project_observations` for `tag: "archived"`, `tag: "no_push"`, `tag: "star_drop"`, and `tag: "step"` to flag maintenance or hype-spike risks.

## Output Format

- **Snapshot**: Full name, links (`url`, `github_url`), domain/tags, license, language, stars, forks, stars/day, last push.
- **What it does**: Concise summary drawn from `summary` and `explainer_md`.
- **Trajectory & Risk Signals**: Sparkline trend, edition record, and any anomaly flags.
- **External Signal Resonance**: Number of signals/sources and key lab citations.
- **Verdict**: Adopt / Evaluate / Watch / Avoid with 2–3 crisp reasons.
