# open-source-ai-skills

[![AgentLensHQ MCP connector - tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.agentlenshq.api/agent-lens-hq/badges/score.svg)](https://glama.ai/mcp/connectors/com.agentlenshq.api/agent-lens-hq)

Open-source AI ecosystem intelligence skills powered by [AgentLensHQ](https://agentlenshq.com).

![Demo: Compare stablyai/orca, ccch1mneyyy/dsh-Go, and pingdotgg/t3code with AgentLensHQ](assets/demo.gif)

<details>
<summary>Sample Markdown output (live snapshot, 2026-12-26, 0 credits)</summary>

| Repository | Stars | 7d Pace | Forks | Language | License | X-Large Rank |
| :--- | ---: | ---: | ---: | :--- | :--- | :--- |
| `stablyai/orca` | 214,526 | +2,718/day | 13,973 | TypeScript | MIT | #1 · 1d (2026-12-26) |
| `ccch1mneyyy/dsh-Go` | 79,147 | +2,075/day | 3,290 | Dart | AGPL-3.0 | #2 · 1d (2026-12-26) |
| `pingdotgg/t3code` | 112,873 | +1,078/day | 18,565 | TypeScript | MIT | #3 · 7d (2026-12-15) |

</details>

## Install

```bash
npx skills add beasaltfish/open-source-ai-skills
```

## Optional: Connect Remote MCP

The 7 public tools require **no API key** and cost **0 credits**:

```bash
claude mcp add --transport http agentlenshq https://api.agentlenshq.com/mcp
```

To enable metered semantic `search` (100 credits/call, 2,000 sign-up credits + up to 5,000 bonus credits at [agentlenshq.com/account](https://agentlenshq.com/account)):

```bash
claude mcp add --transport http agentlenshq https://api.agentlenshq.com/mcp --header "x-api-key: <YOUR_API_KEY>"
```

## Included Skills

| Skill | Role | Purpose |
| :--- | :--- | :--- |
| `agentlenshq-api` | Data layer | 8 MCP tools / REST mapping, exact enums, credit-saving rules |
| `ai-oss-trend-radar` | Workflow | Daily/weekly AI & topic-board trend radar + rising new repos |
| `oss-alternative-finder` | Workflow | Open-source alternative discovery & health verification |
| `github-repo-due-diligence` | Workflow | Single-repo due diligence, star trajectory & anomaly checks |
| `ai-signal-resonance` | Workflow | Official AI lab signal resonance briefing |
| `frontier-lab-tracker` | Workflow | Track open-source output from frontier AI labs/orgs |
| `oss-landscape-comparison` | Workflow | Side-by-side comparison matrix across candidate repos |

## License

MIT
