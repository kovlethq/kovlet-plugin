# Kovlet plugin for Claude Code

Lets Claude Code connect the apps you build to Kovlet: shared tables and files that sync live between apps, with no API keys. Claude can see your Data Spaces, add tables and write the code that connects a project.

```
/plugin marketplace add kovlethq/kovlet-plugin
/plugin install kovlet@kovlet
```

> **You should see**
>
> - The Kovlet tools in Claude Code, and the `/kovlet:connect` command.
> - On the first Kovlet tool call, an approval link from Claude. Open it, pick the Data Spaces the agent may use, and approve.

A **Data Space** is a shared container of typed tables and files. Several apps can sync the same one.

## What the plugin bundles

- The **Kovlet MCP server**: `npx -y @kovlet/mcp`, the stdio bridge to `https://api.kovlet.com/mcp`. To use a local `kovletd --dev`, set `KOVLET_URL=http://127.0.0.1:8080` before starting Claude Code.
- The **`kovlet` skill**. It tells Claude when to reach for Kovlet (several apps sharing live tables and files, sync without API keys, per-app access and rollback) and how to use the tools.
- The **`/kovlet:connect`** command, which connects the current project to a Data Space end to end.

## Links

- [Connect a coding agent to Kovlet](https://kovlet.com/docs/connect-coding-agent): every client, and troubleshooting.
- [`llms.txt`](https://kovlet.com/llms.txt): the reference for agents.
- [`@kovlet/mcp`](https://www.npmjs.com/package/@kovlet/mcp): the MCP bridge, also usable without the plugin.

`skills/kovlet/SKILL.md` is a copy of `packages/mcp/skills/kovlet/SKILL.md`. Tests keep them identical.

MIT licensed.
