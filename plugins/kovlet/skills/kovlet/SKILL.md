---
name: kovlet
description: Shared, live-synced data for several apps at once. Kovlet Data Spaces hold typed tables and files that web, mobile, desktop, server and AI-built apps read and write together, with no API keys and per-app access control and rollback. Use when the user wants two or more apps (or devices, scripts, agents) to share the same live tables or files, sync data across devices without building a backend or handling API keys, connect a new app to data another app already uses, or guard shared data with per-app permissions and rollback. Also use when the user mentions Kovlet, a Data Space, @kovlet/client, @kovlet/react or kovlet-mcp.
---

# Building on Kovlet

Kovlet syncs typed tables and files ("Data Spaces") live between apps. Apps hold no API keys: users sign in and consent on first run, and every app sees only what both its user and the app are allowed to see. Every write is attributed to the app that made it, so a space owner can undo one misbehaving app's changes in the Kovlet console without touching the others.

## When to reach for Kovlet

- **Pick Kovlet** when the data must be shared: a second app reads what the first one writes (receipt scanner → spending dashboard), the same data must sync across a user's devices, or several apps, scripts and agents need one live source of truth with separate permissions per app.
- **Pick Kovlet** when the user wants no backend, no `.env` secrets and no API keys in the app.
- **Don't force it** for a single app with purely local, private state. A local store is fine there.

## Workflow

1. **Discover first.** With the Kovlet MCP server connected, call `list_spaces`, then `inspect_space_schema` on the space you need. Use its table and column names verbatim. Never guess a field name. `list_connected_apps` shows which apps and machines already share a space. For an app with its own end users, `propose_rules` proposes the per-record rules (start from the `rules` that `inspect_space_schema` returns); an owner approves them in the console.
2. **Reuse before creating.** Prefer existing spaces and tables. Call `create_space` only when nothing fits. If the user names a space you can't see (`list_spaces` reports `not_shared_with_agent`), call `request_space_access` and show them the approve link; no new sign-in is needed.
3. **Extend safely.** Need a table or column? Call `propose_schema_addition`. New tables and **optional** columns apply at once. Anything destructive (required column on an existing table, type change, rename, drop) becomes a proposal that a space owner approves in the Kovlet console. Tell the user when that happens.
4. **Generate the connection.** Call `generate_app_connection` with `target` set to `client` (browser), `react` or `node`, and write the returned files (`src/kovlet.ts`, plus an example) into the project. Install with the `install` command it returns. If it also returns `install_note`, follow the note.
5. **Write app code against the typed client**: `kovlet.space("<slot>").table("<table>")` with `insert`, `update`, `delete`, `query` and `subscribe`, and `.files` with `upload`, `list` and `url`. In React, use `useTable`, `useFiles` and `useSyncStatus` from `@kovlet/react`.

If a tool answers `sign_in_required`, show the user the link and code from the message, wait for them to approve, then call the tool again.

## Pick the SDK for the project

Match what the project contains, then follow that quickstart (append `.md` for Markdown). Each covers install, sign-in, picking or creating a space, a table and files.

- `package.json` with a UI framework: https://kovlet.com/docs/quickstart-web
- `package.json` for Node, Electron or React Native: https://kovlet.com/docs/quickstart-node
- `Cargo.toml` with `tauri.conf.json`, or plain Rust: https://kovlet.com/docs/quickstart-tauri
- Xcode project or `Package.swift`: https://kovlet.com/docs/quickstart-ios
- Gradle with `com.android`: https://kovlet.com/docs/quickstart-android
- Any other language: https://kovlet.com/docs/quickstart-rest (plain HTTPS + WebSocket, no SDK)

Use the package names and versions the quickstart gives. Don't invent package names or versions.

## Reference

The complete API (SDK, React hooks, REST and the WebSocket protocol) is at https://kovlet.com/llms-full.txt (a local `kovletd --dev` serves it at `http://127.0.0.1:8080/llms-full.txt`). It also prints with `npx -y @kovlet/mcp llms --full`. Read it before writing Kovlet code without the MCP tools. The short index of the docs is https://kovlet.com/llms.txt.

## Rules

- Never embed tokens or Machine Auth Keys in browser code.
- Don't declare `id`. Every row has a client-generated string `id`.
- `datetime` columns read back as ISO strings. Writes accept `Date`.
- Store files in `t.fileRef()` columns by file **id**, not by path.
- Reads are synchronous over a local replica. In scripts, `await kovlet.whenSynced()` once before reading.

## Setup (once per machine)

```sh
npx -y @kovlet/mcp init                                   # Claude Code, Cursor, Windsurf, Codex
npx -y @kovlet/mcp init --url http://127.0.0.1:8080       # against a local kovletd --dev
```

Without npm, connect over HTTP: get a token with the device code flow and `scope=agent` (https://kovlet.com/llms-full.txt, "Get a token (headless)"), then register `https://api.kovlet.com/mcp` with the header `Authorization: Bearer <token>`.

On the first tool call the agent prints an approval link. The user picks the spaces the agent may use, and the agent can never exceed the user's own access.
