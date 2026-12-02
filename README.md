# Kovlet for Claude Code

[Kovlet](https://kovlet.com) gives every app you build shared, live-synced Data Spaces (typed tables and files), with no API keys. This repository is the Claude Code plugin marketplace for Kovlet, plus the manifests MCP directories read.

## Install

In Claude Code:

```text
/plugin marketplace add kovlethq/kovlet-plugin
/plugin install kovlet@kovlet
```

The `kovlet` plugin adds:

- the **Kovlet MCP server** (`npx -y @kovlet/mcp`, the stdio bridge to `https://api.kovlet.com/mcp`). Set `KOVLET_URL=http://127.0.0.1:8080` before starting Claude Code to use a local [`kovletd --dev`](https://github.com/kovlethq/kovletd).
- the **`kovlet` skill**, which tells Claude when and how to use Kovlet.
- the **`/kovlet:connect`** command, which connects the current project to a Data Space end to end.

On the first Kovlet tool call Claude shows an approval link: open it, pick the Data Spaces the agent may use, and approve.

Other agents (Cursor, Windsurf, Codex): run `npx @kovlet/mcp init`, or see [Connect a coding agent](https://kovlet.com/docs/connect-coding-agent). The skill alone: `npx skills add kovlethq/kovlet-plugin --skill kovlet`.

## Contents

| Path | What |
| --- | --- |
| `.claude-plugin/marketplace.json` | The marketplace (`kovlet`) |
| `plugins/kovlet/` | The plugin: manifest, `.mcp.json`, skill, `/kovlet:connect`, icon |
| `smithery.yaml`, `glama.json` | Smithery and Glama listings |

The files are generated from Kovlet's main repository; please report problems in [kovlethq/kovletd issues](https://github.com/kovlethq/kovletd/issues).

## License

[MIT](LICENSE)
