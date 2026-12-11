---
name: typeship-api
description: Call Typeship's REST API directly with curl or an HTTP client, without the Typeship CLI. Use when no CLI can be installed, when writing code against Typeship's API, or when a raw request is the clearest way. Covers auth, every operation, generation polling, conditional writes, pagination, and the error envelope.
license: MIT
allowed-tools: Bash(curl *), Read, Write
---

# Typeship REST API

- Base URL: `https://typeship.dev/api/v1`
- Contract: https://typeship.dev/openapi.yaml
- Every operation with a curl example: https://typeship.dev/docs/api.md

## Conventions

- **Auth.** Send `Authorization: Bearer ak_...` on every call except `POST /packages`, which also works anonymously, and the Package reads, which also accept that Package's `Package-Token`. An invalid key returns `401`; it never falls back to anonymous access. Create keys in the Console or, signed in as an Organization admin, with `POST /api-keys`; an API key cannot create another key.
- **Errors.** `{errors: [{type, code, message, retryable, suggested_action, docs_url}], request_id}`. Branch on `code` and `retryable`, follow `suggested_action`, and never branch on `message`.
- **Pagination.** Send `?limit=&cursor=`. Lists return `{object: "list", data, has_more, next_cursor, request_id}`. Pass `next_cursor` as `cursor` until `has_more` is false. Unknown query parameters return `400 query_param_invalid`.
- **Request IDs.** Every response has a `Request-Id` header, and JSON bodies repeat it as `request_id`. Include it when reporting a problem.
- **Retries.** Send an `Idempotency-Key` on creates (`POST /projects`, `/targets`, `/deliveries`), updates (`PATCH /projects/{id}`, `/specs/{id}`, `/targets/{id}`, `/deliveries/{id}`, `/drafts/{id}`), generations (`POST /packages`, `POST /projects/{id}/generate`), Spec refreshes (`POST /specs/{id}/refresh`), Target adoptions (`POST /targets/{id}/adopt`), and Release retries (`POST /releases/{id}/retry`). Reuse the same key when retrying the same request. Within 24 hours, the retry returns the original response with `Idempotency-Replayed: true`. The same key with a different request returns `409 idempotency_key_reused`.
- **Conditional writes.** Retrieving a Project, Target, Delivery, Spec, Draft, or API key returns an `ETag` header. Send it as `If-Match` on `PATCH`, `DELETE`, or `POST /api-keys/{id}/revoke`. If the resource changed in between, the write returns `412 precondition_failed` and changes nothing: retrieve it again, reapply your change, and retry. Without `If-Match`, the write applies to the current version.
- **Updates.** `PATCH` leaves omitted fields unchanged, but a supplied object or array replaces the whole field.
- **Rate limits.** Responses carry `RateLimit-*` headers. Anonymous `POST /packages` allows 20 requests a minute per network address.

## Generate one package

```bash
curl -s https://typeship.dev/api/v1/packages \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  ${TYPESHIP_TOKEN:+-H "Authorization: Bearer $TYPESHIP_TOKEN"} \
  -d '{"type":"typescript_sdk","source":{"type":"url","url":{"href":"https://typeship.dev/examples/petstore/openapi.yaml"}}}' > package.json
curl -fsSL -o package.zip -H "Package-Token: $(jq -er .token package.json)" \
  "https://typeship.dev/api/v1/packages/$(jq -er .id package.json)/download"
```

- `type`: `cli`, `mcp`, `typescript_sdk`, `python_sdk`, or `go_sdk`. One request produces one package.
- For a local spec, send its text as `"source":{"type":"inline","inline":"<text>"}`.
- Optional: `identity.package_name` for the TypeScript and Python SDKs, `identity.module_path` for the Go SDK and CLI, and `config` for any type.

The response is `201` with a Package: `{id, object, type, status, identity, spec, file_count, archive: {sha256, size_bytes}, warnings, coverage, claim, expires_at, created_at, updated_at, token, request_id}`.

- **Save the package.** `GET /packages/{id}/download` returns the ZIP before `expires_at` (24 hours). Check it against `archive.sha256` and extract it into an empty directory. `GET /packages/{id}/files` lists files; `GET /files/{file_id}` reads one. Send `token` as `Package-Token`, or an API key from the creating organization. Anyone with the token can read the Package, so keep it private.
- **`coverage`** reports `generated_count`, `omitted_count`, `total_count`, and `omitted_operations`. When capped, it also includes `reason` and a sign-up or upgrade link.
- **`claim.url`** appears on anonymous runs from a URL. Give it to the user: once signed in, they can save the run as a Project within seven days.

## Projects and resources

A Project holds one Spec and its Targets. Each Target generates one package and delivers it through one or more Deliveries (such as a GitHub repository pull request or a hosted MCP endpoint). Plans limit Projects and generated operations; see https://typeship.dev/docs/reference/limits.md.

| Resource | Operations |
| --- | --- |
| Projects | `GET /projects`, `POST /projects` (`{name, spec: {source, patches?, graphql?}, targets: [{name, type, deliveries?, config?}], config?, auto_generate?}`), `GET`/`PATCH`/`DELETE /projects/{project_id}`, `POST /projects/{project_id}/generate` (optional `{target_id}`) |
| Specs | `GET /specs?project_id=`, `GET`/`PATCH /specs/{spec_id}`, `POST /specs/{spec_id}/refresh` (`PATCH` and `refresh` return `generation_ids`) |
| Spec Revisions | `GET /spec-revisions?project_id=&spec_id=`, `GET /spec-revisions/{spec_revision_id}`, `GET /spec-revisions/{spec_revision_id}/files` |
| Targets | `GET /targets?project_id=&status=&type=`, `POST /targets`, `GET`/`PATCH`/`DELETE /targets/{target_id}`, `POST /targets/{target_id}/adopt` (`{version, tag}`) |
| Deliveries | `GET /deliveries?project_id=&target_id=&status=&type=`, `POST /deliveries`, `GET`/`PATCH`/`DELETE /deliveries/{delivery_id}` |
| Authentication checks | `GET /targets/{target_id}?include=authentication` (what a check reads), `POST /authentication-checks` (`credentials` runs now; `browser` returns `browser.command` for the generated CLI), `GET /authentication-checks/{authentication_check_id}` until not `running`, `GET /authentication-checks?target_id=` |
| Hosted origins | `GET /hosted-origins?project_id=&status=&type=`, `GET /hosted-origins/{hosted_origin_id}`, `POST /hosted-origins/{hosted_origin_id}/verify` (publish the DNS record or file in `verification` first) |
| Generations & Files | `GET /generations?project_id=&target_id=&status=&type=`, `GET /generations/{generation_id}`, `GET /generations/{generation_id}/files`, `GET /files/{file_id}` |
| Drafts | `GET /drafts?project_id=&target_id=&status=`, `GET /drafts/{draft_id}` (optional `include`), `PATCH /drafts/{draft_id}` (`{version_next}`), `GET /drafts/{draft_id}/files` (optional `filter`), `POST /drafts/{draft_id}/resolve` (`{expected_head_sha, resolutions}`), `POST /drafts/{draft_id}/recover` (`{expected_default_sha, expected_head_sha}`) |
| Releases | `GET /releases?project_id=&target_id=&release_channel=`, `GET /releases/{release_id}`, `POST /releases/{release_id}/retry` |
| Packages | `POST /packages`, `GET /packages/{package_id}`, `GET /packages/{package_id}/files`, `GET /packages/{package_id}/download` (ZIP) |
| Organization & API keys | `GET /organization` (plan `limits` and `github` status), `GET /repositories`, `GET /api-keys?status=`, `POST /api-keys` (`{name}`; returns `secret` once), `GET /api-keys/{api_key_id}`, `POST /api-keys/{api_key_id}/revoke` |

`spec.source` is either `{type: "url", url: {href, headers?}}` or `{type: "repository", repository: {provider: "github", identifier: "<owner>/<repo>", path}}`. URL headers are never returned; responses show `headers_configured` instead. When updating a URL source, omit `headers` to keep them or send `null` to remove them. Changing the URL without sending headers removes them.

Inline `spec` and `targets` work on `POST /projects` only. After creation, edit the Spec, Targets, and Deliveries through their own endpoints.

### Generate a Project

`POST /projects/{project_id}/generate` returns `202` with one Generation per active Target, each `queued`. Poll `GET /generations/{generation_id}` while its `status` is `queued` or `running`.

- `completed`: the files are saved. Read the Target's Draft (`GET /drafts?target_id=`) for pull-request and delivery state.
- `failed`: the Generation's `errors` explain why. Other Targets continue.
- Starting again while a Target is queued or running returns that same Generation.

Every Generation reports `file_count`. List its files with `GET /generations/{generation_id}/files` and read each with `GET /files/{file_id}`.

More: https://typeship.dev/docs/typeship-api.md
