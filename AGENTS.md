# AGENTS.md

Guidelines for maintaining skills in `agentlenshq/open-source-ai-skills`:

- Keep `skills/agentlenshq-api/SKILL.md` as the single source of truth for MCP tool names, REST endpoints, exact enums, and credit-saving rules.
- Workflow skills should reference `agentlenshq-api` instead of duplicating full enum tables.
- Prefer Remote MCP (`https://api.agentlenshq.com/mcp`) over `curl` fallback.
- Never instruct agents to call the metered `search` tool for browsing, rankings, or known repository lookups — always use the 7 free tools first.
- Keep YAML frontmatter `name` identical to each skill directory name and write crisp, trigger-oriented `description` strings.
