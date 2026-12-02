---
description: Connect this app to a Kovlet Data Space (shared live tables + files, no API keys)
argument-hint: "[what the app should share, e.g. 'expenses from my receipt scanner']"
---

Connect the app in this project to Kovlet so it shares live data with the user's other apps. Goal: $ARGUMENTS

Follow the `kovlet` skill:

1. Call `list_spaces`. If a space already fits the goal, call `inspect_space_schema` on it and reuse its tables and column names verbatim. Only call `create_space` when nothing fits.
2. If a table or column is missing, call `propose_schema_addition`. Tell the user if part of it became a proposal an owner must approve in the Kovlet console.
3. Call `generate_app_connection` with the target that matches this project (`react` for React apps, `client` for other browser apps, `node` for scripts and servers). Write the returned files and run its `install` command.
4. Wire the feature to the typed client (`kovlet.space(...).table(...)`, or `useTable` / `useFiles` in React). Never add API keys or tokens to the app.
5. Finish with a short summary: the space and tables used, the files you wrote, and how to run the app. Mention that the user approves the app on first run and can undo any one app's changes from the Kovlet console.

If a tool answers `sign_in_required`, show the user the approval link and code, wait for them to approve, then retry. The full API reference is https://kovlet.com/llms-full.txt.
