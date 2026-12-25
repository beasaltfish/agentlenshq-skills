---
name: agentlenshq-api
description: Data-layer reference for AgentLensHQ Remote MCP (https://api.agentlenshq.com/mcp) and REST API (https://api.agentlenshq.com). Use whenever fetching trending AI GitHub projects, topic boards, new repos, anomaly observations, project details, lab signal resonance, frontier org hubs, or semantic search.
---

# AgentLensHQ API & Remote MCP Data Layer

## Transport Priority

1. **Prefer Remote MCP** (`https://api.agentlenshq.com/mcp`, stateless Streamable HTTP) when MCP tools are connected.
2. **Fallback to `curl`** against `https://api.agentlenshq.com` when MCP is unavailable.

## Tools & REST Mapping

| MCP Tool | REST Endpoint (`curl` fallback) | Cost | Auth |
| :--- | :--- | :--- | :--- |
| `trending_projects` | `GET /projects/editions/latest/board?key=growth:<period>:<domain>:<size>:<sort>&limit=24` | Free (0) | None |
| `topic_boards` | `GET /projects/topic-boards?window=7d` (optional `&labelKey=<key>`) | Free (0) | None |
| `new_projects` | `GET /projects/editions/latest/new?sort=pace&domain=all&limit=24` | Free (0) | None |
| `project_observations` | `GET /projects/editions/latest/observations?tag=step&domain=all&limit=10` | Free (0) | None |
| `get_project` | `GET /projects/ghp:<owner>%2F<repo>` (numeric `id` is MCP-only) | Free (0) | None |
| `signal_resonance` | `GET /signals/resonance?days=90&scope=all&limit=20` or `GET /signals/resonance/<repo_id>` + `GET /signals?repo_id=<repo_id>` | Free (0) | None |
| `frontier_orgs` | `GET /orgs` or `GET /orgs/<slug>?sort=stars` | Free (0) | None |
| `search` | `GET /query?text=<url_encoded_query>&limit=12` | **100 credits** | `Authorization: Bearer <key>` or `x-api-key: <key>` |

### `curl` Fallback Examples (No MCP Connected)

Use the REST base URL from **Transport Priority** above as `$API_BASE`:

```bash
# 7-day trending AI repos (key = growth:<period>:<domain>:<size>:<sort>)
curl -s "$API_BASE/projects/editions/latest/board?key=growth:7d:all:all:stars_per_day&limit=15"

# Curated topic boards (window = 1d | 7d; optional &labelKey=...)
curl -s "$API_BASE/projects/topic-boards?window=7d"

# Single project profile (URL-encode "/" in owner/repo as "%2F")
curl -s "$API_BASE/projects/ghp:anthropics%2Fclaude-code"

# Metered semantic search (100 credits/call; requires API key)
curl -s -H "x-api-key: $AGENTLENSHQ_API_KEY" "$API_BASE/query?text=open+source+coding+agent&limit=12"
```

## Exact Enums

- **`domain` (15 values + `all`)**: `all`, `robotics`, `coding`, `agents`, `data`, `training`, `inference`, `eval_ops`, `3d`, `llm`, `image`, `video`, `audio_speech`, `vision`, `multimodal`, `other`
- **`size`**: `all`, `small`, `medium`, `large`, `xlarge`
- **`period` (`trending_projects`)**: `1d`, `7d`, `30d`
- **`window` (`topic_boards`)**: `1d`, `7d` (only these two are supported)
- **`sort` (`trending_projects`)**: `stars_per_day`, `growth_pct`, `stars`
- **`sort` (`new_projects`)**: `pace`, `created`
- **`sort` (`frontier_orgs` detail)**: `stars`, `velocity`, `newest`
- **`tag` (`project_observations`)**: `step`, `archived`, `no_push`, `star_drop`
- **`scope` (`signal_resonance` leaderboard)**: `all`, `multi`, `cross`
- **`lang`**: `en`, `zh-CN`, `ja`, `ko`

## Credit-Saving Rules

- Always use the **7 free tools** for browsing, rankings, topic tracks, new releases, anomalies, known repositories (`owner/repo`, `ghp:owner/repo`, or `repo_id`), lab signals, and frontier orgs.
- Only invoke `search` (100 credits/call) for open-ended semantic discovery or finding alternatives when you do not know candidate repo names.
- When calling `search`, set `limit` generously (`10`–`15`) in a **single call** rather than issuing multiple narrow queries.
- On `401` (`api_key_required` / `api_key_invalid`): guide the user to https://agentlenshq.com/account (2,000 sign-up credits + up to 5,000 bonus credits, never expire).
- On `429` (`insufficient_credits`): guide the user to https://agentlenshq.com/pricing. Do **not** blindly retry failed auth or quota errors.
- Always link repositories using the returned `url` (AgentLensHQ profile) and `github_url` (GitHub repo).
