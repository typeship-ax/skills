---
name: typeship-spec-prep
description: Make an OpenAPI (Swagger 2.0, 3.0, 3.1, 3.2) or GraphQL spec generate well with Typeship. Use when Typeship returns SPEC_INVALID or warnings, when method, command, or tool names come out wrong, when pagination or auth is not detected, or before generating from a spec for the first time. Explains what Typeship reads from a spec and how to fix a spec without changing the API.
license: MIT
allowed-tools: Bash(typeship *), Bash(curl *), Read, Edit
---

# Preparing a spec for Typeship

Typeship generates from the spec as written, so names, descriptions, and auth in the spec become the names, help text, and auth of every generated package.

Reference pages, each available as Markdown:

- What Typeship reads from a spec: https://typeship.dev/docs/reference/spec-compatibility.md
- Every generator message and its fix: https://typeship.dev/docs/reference/errors-and-warnings.md

To find one rule or message from the terminal, run `typeship docs search "<message>"`.

## Check the spec

For a spec that is not in a Project yet, generate once and read the warnings:

```bash
typeship packages create --type typescript_sdk --source '{"type":"url","url":{"href":"<spec-url>"}}' | jq '.warnings'
```

A spec Typeship cannot use at all fails with a `SPEC_INVALID` envelope on stderr.

For a Project, refresh the Spec after you change its source:

```bash
typeship specs refresh <spec_id>   # fetch the source and queue automatic generation when enabled
```

## What Typeship reads

The examples use Parcel, a fictional delivery API.

| Spec field | Becomes | Guidance |
| --- | --- | --- |
| `info.title` | Package, client, and environment variable names (`parcel`, `ParcelClient`, `PARCEL_TOKEN`) | Use the product name, not "API". |
| `servers[0].url` | Default base URL | Use an absolute URL. A relative or templated URL without defaults makes every user pass a base URL. |
| `operationId` | Method, command, and tool names (`shipments.list`, `shipments list`, `shipments_list`) | Set one on every operation, named consistently. Names derived from the method and path read worse. |
| `tags` | Resources | One tag per operation. |
| `summary` and `description` | CLI help and MCP tool descriptions | Agents choose tools from these. Keep `summary` to one specific line. |
| `components.securitySchemes` | Client options and CLI auth flags | Supported: HTTP bearer and basic, API key in a header or query, and OAuth 2, which becomes a device-code login when a token URL exists. |
| Response schemas | Typed results and MCP `outputSchema` | `readOnly` and `writeOnly` shape request and response types. `oneOf` and `anyOf` become unions. |
| Pagination parameters and fields | Automatic paging | Detected from `cursor`, `next_cursor`, `has_more`, `page`, `offset`, and `limit`. Otherwise, set the rule in Project config. |

Project config holds behavior a spec cannot express: `retries`, `pagination`, `globals`, `cli`, `mcp`, and `docs_url`. Typeship never requires vendor extensions in the spec.

## Fix without changing the API

**Spec patches** change the spec Typeship reads without editing the source. They apply before every Generation, so they survive regeneration. Use them to set operationIds, summaries, and tags, or to remove operations:

```bash
typeship specs update <spec_id> \
  --patches '[{"op":"set","path":"/paths/~1shipments/get/operationId","value":"listShipments"}]'
```

See https://typeship.dev/docs/projects/spec-patches.md.

## Common messages

| Message | Fix |
| --- | --- |
| `Server URL ... is relative` | Set an absolute `servers[0].url`. |
| `Security scheme ... isn't mapped` | Use HTTP bearer or basic, an API key in a header or query, or OAuth 2. |
| `coverage.omitted_count` is above zero | The plan limited the operation count. The spec is fine. |
| Uploads or streaming operations are missing from the MCP server | Expected. They remain in the SDKs and CLI. |
| Duplicate or renamed commands | Give each operation a distinct `operationId`. |
