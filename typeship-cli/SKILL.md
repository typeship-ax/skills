---
name: typeship-cli
description: Drive Typeship from the terminal with the Typeship CLI. Use to generate a package from a spec, create and configure Projects and Targets, run Generations, resolve Draft conflicts, read Spec Revisions, and interpret the CLI's JSON error envelope. Prefer this over the MCP server in a terminal.
license: MIT
allowed-tools: Bash(typeship *), Read, Write
---

# Typeship CLI

If `typeship --version` fails, install the latest [release](https://github.com/typeship-ax/cli/releases): `curl -fsSL https://typeship.dev/install.sh | sh` on Linux or macOS, or `irm https://typeship.dev/install.ps1 | iex` in Windows PowerShell. Both verify `checksums.txt` before installing.

- Results are JSON on stdout. Errors are one JSON envelope on stderr.
- Exit codes: 0 success, 1 the request failed, 2 a usage error or a required confirmation.
- `typeship <resource> <command> --help` shows every flag. `references/commands.md` lists every command, and `references/agent-contract.md` summarizes the agent contract.

## Start

```bash
typeship auth check --format json     # {status: ok | action_required, source, next_steps}
typeship login --no-browser           # only when organization work needs a credential; give the link to the user
```

An existing `TYPESHIP_TOKEN` or stored login works without `login`. Anonymous generation needs neither.

## Generate one package

```bash
typeship packages create --type cli \
  --source '{"type":"url","url":{"href":"https://typeship.dev/examples/petstore/openapi.yaml"}}' > petstore-cli.json
typeship packages download "$(jq -er .id petstore-cli.json)" \
  --package-token "$(jq -er .token petstore-cli.json)" --out petstore-cli.zip
mkdir -p petstore-cli && unzip -q petstore-cli.zip -d petstore-cli
```

- `--type`: `cli`, `mcp`, `typescript_sdk`, `python_sdk`, `go_sdk`. Each run produces one Package, readable for 24 hours.
- For a local file, pass the text inline: `--source "{\"type\":\"inline\",\"inline\":$(jq -Rs . < openapi.yaml)}"`.
- `packages create` prints the Package: `{id, type, file_count, archive, warnings, coverage, claim, expires_at, token, request_id}`. `packages download <id> --out <file>` saves the ZIP; `packages files list <id>` lists files.
- Anonymous runs allow 20 requests a minute per network address.

Every result includes `coverage`. When `coverage.omitted_count` is above zero, `coverage.omitted_operations` lists the operations that were not generated. Report "generated N of M operations" using `coverage.generated_count` and `coverage.total_count`, then act on `coverage.reason`:

- `reason: "anonymous"`: offer sign-up at `signup_url`. Do not promise that a Free plan generates every operation.
- `reason: "free_plan"`: the user is already signed in. Send them to `upgrade_url`, not back to login.

An anonymous run from a URL may include `claim.url`, which lets a signed-in user save the run as a Project within seven days.

## Projects and Targets

A Project holds one Spec and its Targets. Each Target generates one package and can deliver it to a repository as a pull request. Plans limit Projects and generated operations; see https://typeship.dev/docs/reference/limits.md.

Reuse before creating. Run `typeship projects list --all`, retrieve any Project whose Spec has the same source URL or repository path, and run `typeship targets list --project-id <project_id> --all`. Add only the Targets that are missing.

```bash
typeship projects create --name "Petstore" \
  --spec '{"source":{"type":"url","url":{"href":"https://typeship.dev/examples/petstore/openapi.yaml"}}}' \
  --targets '[{"name":"Petstore CLI","type":"cli"}]'
typeship targets create --project-id <project_id> --name "Petstore SDK" --type typescript_sdk
typeship deliveries create --data '{"target_id":"<target_id>","type":"repository","repository":{"provider":"github","identifier":"<owner>/<repo>"}}'
typeship generations list --project-id <project_id>  # review the automatically started Generations
```

- For a spec in GitHub, use `{"source":{"type":"repository","repository":{"provider":"github","identifier":"<owner>/<repo>","path":"openapi.yaml"}}}`. The Project regenerates when any file in the spec changes.
- New Projects start automatic generation by default. Review the first Generation and its pull request; pass `--auto-generate false` when creating a Project if you need manual generation.
- `projects generate` queues one Generation per active Target, prints their IDs, and returns without waiting. Run `typeship generations get <generation_id> --fields status` until `status` is `completed` or `failed`, or pass `--wait` to wait for all of them: progress goes to stderr, and the exit code is 1 if any fails. A pull request opens only when the generated package differs from the repository; check the Target's Draft and Delivery status, since no commit or pull request is created when the package already matches.
- Retrieve a resource before changing it. Updates replace whole objects and arrays, such as `config` or a Delivery's `repository`, so merge your change into the current value. Change a Target's Deliveries with `typeship deliveries create`, `update`, and `delete`.

Reading results and history:

```bash
typeship generations list --project-id <project_id>
typeship generations get <generation_id>
typeship generations files list <generation_id>
typeship files get <file_id>
typeship releases list --target-id <target_id>
typeship specs get <spec_id>
typeship spec-revisions list --spec-id <spec_id>
typeship spec-revisions files list <spec_revision_id>
```

Commands that delete, replace, or start work need `--force`: deletes, `projects update`, `projects generate`, `targets adopt`, `drafts resolve`, `drafts recover`, and `releases retry`. Confirm with the user first: `typeship projects delete <project_id> --force`.

## Resolve a Draft conflict

A Target delivered to a repository keeps one Draft pull request. When a new Generation, the default branch, or an earlier Draft changes a file the user also changed, the Draft stops at a conflict until someone decides.

1. Read the Target's `draft_id` with `typeship targets get <target_id>`, run `typeship drafts get <draft_id>`, and act on `status`:

   | `status` | Next step |
   | --- | --- |
   | `action_required` with `reason: conflict` | Continue with step 2. |
   | `action_required` with another `reason` | `history_rewritten`: read the recovery inputs with `typeship drafts get <draft_id> --include history_recovery`, then ask the user to approve history recovery. `checks_failed`, `review_failed`, `checks_unavailable`: follow each entry in the Draft's `errors`, then fix the package, check, title, or version. |
   | `idle` | Run `typeship projects generate <project_id> --force`. |
   | `running` | Retrieve the Draft again. |
   | `ready` | The pull request can be merged, with the user's approval. |
   | `merged` | The Draft is final; retrieve the Target for its next `draft_id`. |

   Note `head_sha`. Every decision applies to that revision.
2. Run `typeship drafts files list <draft_id> --filter conflicted`. Each file lists `conflict.type`, `conflict.source`, and `sides`, the file IDs of its base, yours, and generated versions. Read one with `typeship files get <file_id>`. Files over 24 KiB arrive in chunks; pass `next_cursor` to continue.
3. Once the user approves the decisions, save them:

   ```bash
   typeship drafts resolve <draft_id> --force \
     --expected-head-sha <head_sha> \
     --resolutions '[{"path":"<path>","keep":"yours"}]'
   ```

   `keep` is `yours`, `generated`, or `content`. With `content`, send the merged text in `content` and the file `mode`; for a binary file, send base64 in `content` with `"encoding":"base64"`. `content: null` deletes the file.
4. The command returns the Draft. When `conflict_decided_count` equals `conflict_count`, Typeship continues the Draft automatically. The next merge stage can report new conflicts, so start again at step 1.

Committing to the Draft does not resolve a conflict. To drop customizations that do not conflict, include those paths in `typeship drafts resolve <draft_id> --force` with `keep: "generated"`. A listed file that exists only in the Draft is deleted.

## Error codes

```json
{"status":"action_required","issues":[{"category":"NO_AUTH","message":"..."}],"next_steps":["..."]}
```

Branch on `issues[].category`. When the API rejected the request, `issues[].code` holds its own error code, such as `spec_invalid` or `target_busy`, for a finer decision.

| `category` | Do |
| --- | --- |
| `NO_AUTH` | Set `TYPESHIP_TOKEN` or run `typeship login --no-browser`. Anonymous `packages create` still works. |
| `AUTH_INVALID` | The key is wrong or revoked. Ask the user for a new one. |
| `PERMISSION_DENIED` | The key is valid but lacks access. Ask the user for a key with access; do not retry. |
| `CONFLICT` | The resource changed or is busy. Follow `next_steps`, read the resource again, then retry once. |
| `PLAN_LIMIT` | The plan does not allow this. `next_steps` has the upgrade link. Do not retry. |
| `RATE_LIMITED` | Wait the number of seconds named, then retry once. |
| `SPEC_INVALID` | The spec cannot be used. Switch to `typeship-spec-prep`. |
| `CONFIRMATION_REQUIRED` | The command needs `--force`. Confirm with the user first. |
| `NETWORK_ERROR` | Check the network and base URL, then retry once if `retryable` is true. If `detail.outcome` is `unknown`, the write may have been applied: rerun with `--idempotency-key` from `detail`, or check the resource first. |
| `REDIRECT_FAILED` | The API redirected in a way the CLI cannot follow. Check the base URL; do not retry. |

## Documentation

`typeship docs search "<term>"` searches the docs. `typeship docs read <page>` prints a page, and `typeship docs <resource> <command>` prints one command's reference.
