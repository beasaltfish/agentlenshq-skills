# open-source-ai-skills

[![AgentLensHQ MCP connector - tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.agentlenshq.api/agent-lens-hq/badges/score.svg)](https://glama.ai/mcp/connectors/com.agentlenshq.api/agent-lens-hq)

Give your AI coding agent live GitHub star velocity, semantic repo discovery, and official AI lab signals — so it stops recommending stale or overhyped repos. Powered by [AgentLensHQ](https://agentlenshq.com).

![Demo: Compare stablyai/orca vs pingdotgg/t3code with AgentLensHQ](assets/demo-compare.gif)

<details>
<summary>Sample comparison output (live snapshot, 2026-12-28 · 0 credits · no API key)</summary>

| Repository | Stars | 7d Pace | Forks | Language | License | Last Push | X-Large Rank |
| :--- | ---: | ---: | ---: | :--- | :--- | :--- | :--- |
| [`stablyai/orca`](https://github.com/stablyai/orca) | 218,549 | +2,666/day | 14,263 | TypeScript | MIT | 2026-12-28 | #1 · 7d |
| [`pingdotgg/t3code`](https://github.com/pingdotgg/t3code) | 114,736 | +1,093/day | 18,805 | TypeScript | MIT | 2026-12-28 | #3 · 7d |

**Decision Guide**
- **Choose `stablyai/orca`** if you want parallel workspaces, Slack/Linear/GitHub triggers, and #1 growth momentum (2.4× faster daily star velocity).
- **Choose `pingdotgg/t3code`** if you want a lightweight local control plane driving your existing agent logins with the largest fork community (18.8k forks, MIT).

</details>

## Quick Start

Install the skills into your coding agent:

```bash
npx skills add beasaltfish/open-source-ai-skills
```

> **Zero-config start:** 7 of 8 tools cost **0 credits** and require **no API key**. Even without connecting Remote MCP, every skill works out of the box via the public REST API fallback.

### Optional: Connect Remote MCP

Connect the stateless Remote MCP server for faster native tool calls (**0 credits, no API key** for all 7 public tools):

```bash
claude mcp add --transport http agentlenshq https://api.agentlenshq.com/mcp
```

To enable metered semantic `search` (natural-language repo discovery — 100 credits/call; **2,000 free sign-up credits + up to 5,000 bonus credits, never expire** at [agentlenshq.com/account](https://agentlenshq.com/account)):

```bash
claude mcp add --transport http agentlenshq https://api.agentlenshq.com/mcp --header "x-api-key: <YOUR_API_KEY>"
```

## What You Can Ask

### 1. Discover & vet open-source tools by natural language (`semantic search` + free live checks)

Ask for a category, workflow, or open-source alternative — the agent runs one semantic search, then verifies every candidate live for star velocity, license compatibility, and recent commits so you never get recommended an abandoned repo.

> *"Find actively maintained open-source AI tools for Blender & 3D creation."*

![Demo: Natural-language discovery and live vetting for Blender and 3D AI tools](assets/demo-discover.gif)

<details>
<summary>Sample discovery output (live snapshot, 2026-12-28 · 1 semantic search + free live checks)</summary>

| Repository | Stars | 7d Pace | License | Last Push | Best Fit |
| :--- | ---: | ---: | :--- | :--- | :--- |
| [`arjun988/blender-skills`](https://github.com/arjun988/blender-skills) | 9,980 | +162/day | MIT | 2026-12-27 | 95 Blender MCP skills for Claude Code, Cursor & Codex |
| [`Bndrwe/bob`](https://github.com/Bndrwe/bob) | 4,471 | +285/day | MIT | 2026-12-28 | Dependency-free 3D modeling, lighting & render engine for AI agents |
| [`Mixar-AI/mixar-app`](https://github.com/Mixar-AI/mixar-app) | 680 | +1.3/day | GPL-3.0 | 2026-12-25 | Custom Blender 5.3 fork with in-app chat agent & texture painting |

- **Top pick:** `arjun988/blender-skills` for driving Blender directly from your coding agent, or `Bndrwe/bob` (+285/day breakout) for zero-setup headless 3D generation.
- **Skipped:** `huggingface/meshgen` (959 stars, +0.3/day, last push 2026-10-22) — lower recent momentum.

</details>

### 2. Compare competing repos before choosing (`0 credits · no API key`)

> *"Compare `stablyai/orca` vs `pingdotgg/t3code` — which is growing faster, better maintained, and which should I pick?"*

Builds a side-by-side matrix (stars, 7-day pace, forks, license, last push, external lab citations) and a clear **"Choose X if… / Choose Y if…"** decision guide.

### 3. Due diligence on a viral repo — real traction or weekend hype? (`0 credits · no API key`)

> *"Run due diligence on `<owner/repo>` — is it safe to adopt or just hype?"*

Checks star trajectory, anomaly flags (`step` spikes, `no_push`, `archived`, `star_drop`), license, and official lab citations, ending with an **Adopt / Evaluate / Watch / Avoid** verdict.

### 4. Filter star noise with cross-lab signal resonance (`0 credits · no API key`)

> *"Which open-source AI repos are being cited across multiple frontier AI lab blogs in the last 90 days?"*

Surfaces projects cited by official engineering blogs and research posts across multiple frontier labs — a high-signal consensus filter you cannot get from GitHub Trending.

### 5. Domain trend radar & frontier lab tracker (`0 credits · no API key`)

> *"Give me this week's trend radar for `coding`, `agents`, and `3d` — including brand-new breakout repos."*
>
> *"What did Anthropic, DeepSeek, and Qwen open-source recently?"*

Tracks velocity across 15 AI domains, curated topic boards, brand-new breakout repos, step-jump anomalies, and curated frontier lab hubs.

## Included Skills

| Skill | Cost | What It Does |
| :--- | :--- | :--- |
| [`oss-landscape-comparison`](skills/oss-landscape-comparison/SKILL.md) | Free (0) | Side-by-side comparison matrix & decision guide across 2–6 repos |
| [`oss-alternative-finder`](skills/oss-alternative-finder/SKILL.md) | 100 credits + Free checks | Natural-language discovery & live health verification of OSS alternatives |
| [`github-repo-due-diligence`](skills/github-repo-due-diligence/SKILL.md) | Free (0) | Single-repo due diligence, star trajectory, anomaly flags & verdict |
| [`ai-signal-resonance`](skills/ai-signal-resonance/SKILL.md) | Free (0) | Official AI lab blog & research citation resonance briefing |
| [`ai-oss-trend-radar`](skills/ai-oss-trend-radar/SKILL.md) | Free (0) | Daily/weekly domain trends, topic boards, new breakouts & step-jumps |
| [`frontier-lab-tracker`](skills/frontier-lab-tracker/SKILL.md) | Free (0) | Track recent OSS output & velocity leaders from frontier AI labs |
| [`agentlenshq-api`](skills/agentlenshq-api/SKILL.md) | Data layer | 8 MCP tools / REST API mapping, exact enums & credit-saving rules |

## License

MIT
