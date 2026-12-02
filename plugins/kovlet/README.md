# Kovlet plugin for Claude Code

Shared, live-synced Data Spaces (typed tables + files) for every app you build, with no API keys.

```
/plugin marketplace add kovlethq/kovlet-plugin
/plugin install kovlet@kovlet
```

The plugin bundles:

- the **Kovlet MCP server** (`npx -y @kovlet/mcp`, the stdio bridge to `https://api.kovlet.com/mcp`; set `KOVLET_URL=http://127.0.0.1:8080` before starting Claude Code to use a local `kovletd --dev`),
- the **`kovlet` skill**, which tells Claude when to reach for Kovlet (several apps sharing live tables and files, sync without API keys, per-app access and rollback) and how to use the tools,
- the **`/kovlet:connect`** command, which connects the current project to a Data Space end to end.

On the first Kovlet tool call Claude shows an approval link: open it, pick the Data Spaces the agent may use, and approve.

`skills/kovlet/SKILL.md` is a copy of `packages/mcp/skills/kovlet/SKILL.md` (tests keep them identical). Reference for agents: https://kovlet.com/llms.txt
