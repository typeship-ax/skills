---
name: typeship-ci
description: Run Typeship in a pipeline - trigger a Project's normal pull requests, or generate a package into the checkout the job commits. Use when the user wants Typeship in GitHub Actions or another CI system.
license: MIT
allowed-tools: Bash(typeship *), Read, Write
---

# Typeship in CI

A Project that delivers to repositories regenerates when its spec changes and opens the pull requests itself, so most teams do not need CI for generation. Use CI to trigger that on your own schedule, or to generate a package into the repository the job commits to. Full guide: https://typeship.dev/docs/guides/ci.md.

## Authenticate

Create an API key in the console at https://typeship.dev/console/keys and store it as the secret `TYPESHIP_TOKEN`. The CLI reads it from the environment, so the job needs no login step.

## Trigger a Project's pull requests

```yaml
- run: typeship --version
- run: typeship projects generate <project_id> --yes
  env:
    TYPESHIP_TOKEN: ${{ secrets.TYPESHIP_TOKEN }}
```

`--yes` gives the confirmation the CLI asks for before it generates, since no one is present to answer in CI. This runs the same pipeline as a spec change. It records the Spec Revision, then opens or updates one pull request per changed Target, with a compatibility report and version check. The command queues one Generation per active Target, prints their IDs, and returns without waiting, so a later step that depends on the result must run `typeship generations get <generation_id> --fields status` until `status` is `completed` or `failed`. Check the Target's Draft and Delivery status; no commit or pull request is created when the package already matches.

Do not write this command's output into the checkout. The pull requests already deliver the packages, and a second copy bypasses their review.

## Generate into this checkout

When the job itself owns the commit, create one Package and extract its ZIP:

```bash
typeship packages create --type typescript_sdk \
  --source '{"type":"url","url":{"href":"<spec-url>"}}' > typescript.json
typeship packages download "$(jq -er .id typescript.json)" \
  --package-token "$(jq -er .token typescript.json)" --out typescript.zip
mkdir -p packages/typescript && unzip -q typescript.zip -d packages/typescript
```

Plans limit how many operations are generated. Check `coverage.omitted_count` and `coverage.reason` in the output; see https://typeship.dev/docs/reference/limits.md.

## Failures

Failures print one JSON envelope on stderr with `issues[].category`, plus `issues[].code` when the API sent its own error code. The exit code is 1 for a failed request and 2 for a usage error. Fail the job on any non-zero exit and print stderr to the log.
