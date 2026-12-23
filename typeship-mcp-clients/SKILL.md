---
name: typeship-mcp-clients
description: Connect Typeship's hosted MCP server (typeship.dev/mcp), or an MCP server Typeship generated for an API, to an agent client - Claude Code, Codex, Cursor, VS Code, Windsurf, Gemini CLI, OpenCode, Zed, Claude Desktop, claude.ai. Use when the user wants an agent client wired to Typeship or to a generated package's MCP server.
license: MIT
allowed-tools: Bash(typeship *), Bash(claude mcp *), Bash(codex mcp *), Read, Write
---

# Connecting MCP clients

## Choose the server

**Typeship's own server** uses Streamable HTTP and supports MCP 2025-11-25 and 2026-07-28. Docs: https://typeship.dev/docs/mcp.md.

| Endpoint | Use |
| --- | --- |
| `https://typeship.dev/mcp` | The default. A person signs in with OAuth, choosing one organization and approving `typeship:read`, `typeship:generate`, and `typeship:write`. Automation sends `Authorization: Bearer ak_...` instead. |
| `https://typeship.dev/mcp/readonly` | The same tools without writes, even when the credential allows them. |
| `https://typeship.dev/mcp/public` | No sign-in. Exactly nine tools: `typeship_api_search`, `typeship_api_details`, `query_docs`, `submit_docs_feedback`, `packages_create` (25 operations), `packages_get`, `packages_files_list`, `packages_download`, and `files_get`. |

An invalid credential returns HTTP 401. A missing OAuth capability returns HTTP 403 with a challenge to approve it.

**A generated server** speaks the same protocol and uses the auth of the API it wraps. It runs locally from its `<api>-mcp` npm package, or at a Project's hosted endpoint, `https://typeship.dev/mcp/<slug>`. Docs: https://typeship.dev/docs/guides/mcp-clients.md.

## Install

```bash
typeship mcp install --all     # adds typeship's server to every detected client, including Cursor
npx -y <api>-mcp               # starts a generated server; its README has the client entry
```

`mcp install` prints each file it wrote. Keep each client's default protocol settings.

To configure a client by hand:

- **Claude Code:** `claude mcp add --transport http typeship https://typeship.dev/mcp` signs in. For a key, add `--header 'Authorization: Bearer ${TYPESHIP_TOKEN}'`; the single quotes keep the variable unexpanded.
- **Codex:** `codex mcp add typeship --url https://typeship.dev/mcp && codex mcp login typeship`. For a key, use `--bearer-token-env-var TYPESHIP_TOKEN` instead of `login`.
- **Cursor:** merge `{"mcpServers":{"typeship":{"url":"https://typeship.dev/mcp"}}}` into `.cursor/mcp.json`, then enable the server in Cursor's MCP settings.
- **JSON config clients:** `.mcp.json` uses `{"mcpServers":{"typeship":{"type":"http","url":"https://typeship.dev/mcp"}}}`. VS Code uses `servers` in `.vscode/mcp.json`, Windsurf uses `serverUrl`, Gemini CLI uses `httpUrl`, and OpenCode uses `mcp` with `"type":"remote"`. For a key, add `"headers":{"Authorization":"Bearer <reference>"}` in the client's own syntax: `${TYPESHIP_TOKEN}` in `.mcp.json`, `${env:TYPESHIP_TOKEN}` in Cursor, VS Code, and Windsurf, and `{env:TYPESHIP_TOKEN}` in OpenCode. Gemini CLI and Zed do not expand variables in headers; let them sign in instead.
- **Claude Desktop and claude.ai:** add `https://typeship.dev/mcp` as a custom connector. The CLI does not configure Claude Desktop; configure a local generated server manually in its config file.

Never write a literal key into a client config. Reference the environment variable.

## Verify

`typeship doctor` (or `<bin> doctor` for a generated package) reports which clients are detected and configured. In the client, list the tools: `/mcp/public` shows exactly nine, and a signed-in connection shows only what the approved capabilities and the member's role allow.

## Save a generated package

`packages_create` returns a Package with an `id` and a `token`. Pass the token as `package_token` to the other Package tools until `expires_at` (24 hours).

1. With Typeship's local MCP server (`@typeship-ax/mcp`), call `typeship_api_read` with `operation: "packages_download"`, the `package_id`, and the `package_token`; it saves the ZIP and returns `saved_to`. On a hosted connection, read files with `packages_files_list` and `files_get`, or download `https://typeship.dev/api/v1/packages/<id>/download` with the terminal and a `Package-Token` header.
2. Check the ZIP against `archive.sha256` and extract it into an empty directory.
3. Read the package's README to build and use it.

Do not create the Package again to read its files. Anyone with the token can read the Package, so keep it private.
