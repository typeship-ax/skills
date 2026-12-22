# Typeship CLI commands

Generated from the CLI package’s `api.json` and built-in command discovery by scripts/check-skills.mts; do not edit. `typeship <resource> <command> --help` prints the same for one command.

## projects

### typeship projects create

POST /projects: Create a Project

| flag | type | required | description |
| --- | --- | --- | --- |
| `--name` | string | yes |  |
| `--spec` | object | yes |  |
| `--targets` | object[] | yes | Initial first-class Targets. More than one may use the same type with different identities or Deliveries. |
| `--auto-generate` | boolean |  | Whether Typeship should regenerate automatically when the source or saved configuration changes. Default: true. |
| `--config` | json |  | Shared defaults inherited by every Target. GraphQL settings belong in spec.graphql. |
| `--idempotency-key` | string |  | Identifies one logical write for 24 hours. The key is scoped to the authenticated organization and operation; generation without an organization uses a hashed network identity. Retrying the same method, path, query, If-Match header, and JSON body replays the original response. Reusing the key with changed intent returns 409. After expiry the key starts a new write. |

### typeship projects list

GET /projects: List Projects

| flag | type | required | description |
| --- | --- | --- | --- |
| `--limit` | number |  | Maximum number of resources to return. Omit for 20; otherwise supply base-10 digits representing an integer from 1 to 100. Empty, malformed, or out-of-range values return 400 input_invalid. List query parameters must appear only once; repeated or unrecognized parameters return 400 query_param_invalid. Default: 20. |
| `--cursor` | string |  | Opaque cursor from the preceding page's next_cursor. Valid only for the same organization, operation, filters, and ordering that issued it. Omit to start at the first page. Empty or malformed cursors, and cursors issued for different filters, return 400 cursor_invalid; start again from the first page. Repeated cursors return 400 query_param_invalid. The page limit may change between requests. |

### typeship projects get <project_id>

GET /projects/{project_id}: Get a Project

### typeship projects update <project_id>

PATCH /projects/{project_id}: Update a Project (destructive: needs --force)

| flag | type | required | description |
| --- | --- | --- | --- |
| `--name` | string |  |  |
| `--auto-generate` | boolean |  |  |
| `--config` | json |  | Replaces the Project's shared Target defaults. Send null to clear them. |
| `--if-match` | string |  | ETag from a preceding response. The write applies only if the resource still has that version; otherwise it returns 412 precondition_failed without changes. Omit to write the current version. See https://typeship.dev/docs/typeship-api#conditional-writes. |
| `--idempotency-key` | string |  | Identifies one logical write for 24 hours. The key is scoped to the authenticated organization and operation; generation without an organization uses a hashed network identity. Retrying the same method, path, query, If-Match header, and JSON body replays the original response. Reusing the key with changed intent returns 409. After expiry the key starts a new write. |

### typeship projects delete <project_id>

DELETE /projects/{project_id}: Delete a Project (destructive: needs --force)

| flag | type | required | description |
| --- | --- | --- | --- |
| `--if-match` | string |  | ETag from a preceding response. The write applies only if the resource still has that version; otherwise it returns 412 precondition_failed without changes. Omit to write the current version. See https://typeship.dev/docs/typeship-api#conditional-writes. |

### typeship projects generate <project_id>

POST /projects/{project_id}/generate: Generate a Project's Targets (needs --force)

| flag | type | required | description |
| --- | --- | --- | --- |
| `--target-id` | string |  | Stable identifier for one configured generated product. Accepts an ID or an exact name (resolved via targets_list). IDs come from targets_list. |
| `--idempotency-key` | string |  | Identifies one logical write for 24 hours. The key is scoped to the authenticated organization and operation; generation without an organization uses a hashed network identity. Retrying the same method, path, query, If-Match header, and JSON body replays the original response. Reusing the key with changed intent returns 409. After expiry the key starts a new write. |

## specs

### typeship specs list

GET /specs: List Specs

| flag | type | required | description |
| --- | --- | --- | --- |
| `--limit` | number |  | Maximum number of resources to return. Omit for 20; otherwise supply base-10 digits representing an integer from 1 to 100. Empty, malformed, or out-of-range values return 400 input_invalid. List query parameters must appear only once; repeated or unrecognized parameters return 400 query_param_invalid. Default: 20. |
| `--cursor` | string |  | Opaque cursor from the preceding page's next_cursor. Valid only for the same organization, operation, filters, and ordering that issued it. Omit to start at the first page. Empty or malformed cursors, and cursors issued for different filters, return 400 cursor_invalid; start again from the first page. Repeated cursors return 400 query_param_invalid. The page limit may change between requests. |
| `--project-id` | string |  | Unique identifier for a project. Accepts an ID or an exact name (resolved via projects_list). IDs come from projects_list. |

### typeship specs get <spec_id>

GET /specs/{spec_id}: Get a Spec

| flag | type | required | description |
| --- | --- | --- | --- |
| `--include` | authentication[] |  | Add related data to the response, comma-separated. authentication adds authentication, what Typeship read about authentication from the latest revision. |

### typeship specs update <spec_id>

PATCH /specs/{spec_id}: Update a Spec

| flag | type | required | description |
| --- | --- | --- | --- |
| `--source` | json |  | Where a Spec comes from. Packages take `url` or `inline`; Projects take `url` or `repository`, because a Project fetches its Spec again on every refresh. |
| `--patches` | object[] |  | Replace all patches in order. An empty array removes every patch; null is invalid. |
| `--graphql` | json |  | Replace all GraphQL settings. Null or an empty object clears them. |
| `--if-match` | string |  | ETag from a preceding response. The write applies only if the resource still has that version; otherwise it returns 412 precondition_failed without changes. Omit to write the current version. See https://typeship.dev/docs/typeship-api#conditional-writes. |
| `--idempotency-key` | string |  | Identifies one logical write for 24 hours. The key is scoped to the authenticated organization and operation; generation without an organization uses a hashed network identity. Retrying the same method, path, query, If-Match header, and JSON body replays the original response. Reusing the key with changed intent returns 409. After expiry the key starts a new write. |

### typeship specs refresh <spec_id>

POST /specs/{spec_id}/refresh: Refresh a Spec

| flag | type | required | description |
| --- | --- | --- | --- |
| `--idempotency-key` | string |  | Identifies one logical write for 24 hours. The key is scoped to the authenticated organization and operation; generation without an organization uses a hashed network identity. Retrying the same method, path, query, If-Match header, and JSON body replays the original response. Reusing the key with changed intent returns 409. After expiry the key starts a new write. |

## spec-revisions

### typeship spec-revisions list

GET /spec-revisions: List Spec Revisions

| flag | type | required | description |
| --- | --- | --- | --- |
| `--limit` | number |  | Maximum number of resources to return. Omit for 20; otherwise supply base-10 digits representing an integer from 1 to 100. Empty, malformed, or out-of-range values return 400 input_invalid. List query parameters must appear only once; repeated or unrecognized parameters return 400 query_param_invalid. Default: 20. |
| `--cursor` | string |  | Opaque cursor from the preceding page's next_cursor. Valid only for the same organization, operation, filters, and ordering that issued it. Omit to start at the first page. Empty or malformed cursors, and cursors issued for different filters, return 400 cursor_invalid; start again from the first page. Repeated cursors return 400 query_param_invalid. The page limit may change between requests. |
| `--project-id` | string |  | Unique identifier for a project. Accepts an ID or an exact name (resolved via projects_list). IDs come from projects_list. |
| `--spec-id` | string |  | Unique identifier for a project's logical API Spec. |

### typeship spec-revisions get <spec_revision_id>

GET /spec-revisions/{spec_revision_id}: Get a Spec Revision

## spec-revisions files

### typeship spec-revisions files list <spec_revision_id>

GET /spec-revisions/{spec_revision_id}/files: List a Spec Revision's files

| flag | type | required | description |
| --- | --- | --- | --- |
| `--limit` | number |  | Maximum number of resources to return. Omit for 20; otherwise supply base-10 digits representing an integer from 1 to 100. Empty, malformed, or out-of-range values return 400 input_invalid. List query parameters must appear only once; repeated or unrecognized parameters return 400 query_param_invalid. Default: 20. |
| `--cursor` | string |  | Opaque cursor from the preceding page's next_cursor. Valid only for the same organization, operation, filters, and ordering that issued it. Omit to start at the first page. Empty or malformed cursors, and cursors issued for different filters, return 400 cursor_invalid; start again from the first page. Repeated cursors return 400 query_param_invalid. The page limit may change between requests. |

## targets

### typeship targets create

POST /targets: Create a Target

| flag | type | required | description |
| --- | --- | --- | --- |
| `--project-id` | string | yes | Unique identifier for a project. Accepts an ID or an exact name (resolved via projects_list). IDs come from projects_list. |
| `--name` | string | yes |  |
| `--type` | enum | yes | Package type selected by a Target. Several Targets may use the same type. The CLI is a self-contained command-line package and requires no SDK Target. |
| `--status` | active\|disabled |  | Default: "active". |
| `--release-channel` | stable\|prerelease |  | Default: "stable". |
| `--checks` | object |  | Required checks run against the code in the Draft. Generated checks and customer commands share one reproducible workflow; repository_required names existing repository checks. Supplying checks replaces all settings. Omitted generated restores build, package, and public_entrypoint; omitted repository_required and customer restore empty lists. An empty object restores these defaults. An empty array clears the corresponding list. |
| `--config` | json |  | Target-specific overrides merged over Project.config. GraphQL settings are rejected here and belong to the Spec. |
| `--deliveries` | json[] |  |  |
| `--idempotency-key` | string |  | Identifies one logical write for 24 hours. The key is scoped to the authenticated organization and operation; generation without an organization uses a hashed network identity. Retrying the same method, path, query, If-Match header, and JSON body replays the original response. Reusing the key with changed intent returns 409. After expiry the key starts a new write. |

### typeship targets list

GET /targets: List Targets

| flag | type | required | description |
| --- | --- | --- | --- |
| `--limit` | number |  | Maximum number of resources to return. Omit for 20; otherwise supply base-10 digits representing an integer from 1 to 100. Empty, malformed, or out-of-range values return 400 input_invalid. List query parameters must appear only once; repeated or unrecognized parameters return 400 query_param_invalid. Default: 20. |
| `--cursor` | string |  | Opaque cursor from the preceding page's next_cursor. Valid only for the same organization, operation, filters, and ordering that issued it. Omit to start at the first page. Empty or malformed cursors, and cursors issued for different filters, return 400 cursor_invalid; start again from the first page. Repeated cursors return 400 query_param_invalid. The page limit may change between requests. |
| `--status` | active\|disabled |  | Only Targets with this status. |
| `--type` | enum |  | Package type selected by a Target. Several Targets may use the same type. The CLI is a self-contained command-line package and requires no SDK Target. |
| `--project-id` | string |  | Unique identifier for a project. Accepts an ID or an exact name (resolved via projects_list). IDs come from projects_list. |

### typeship targets get <target_id>

GET /targets/{target_id}: Get a Target

| flag | type | required | description |
| --- | --- | --- | --- |
| `--include` | authentication[] |  | Add related data to the response, comma-separated. authentication adds authentication, what an authentication check of the Target reads. |

### typeship targets update <target_id>

PATCH /targets/{target_id}: Update a Target

| flag | type | required | description |
| --- | --- | --- | --- |
| `--name` | string |  |  |
| `--status` | active\|disabled |  |  |
| `--release-channel` | stable\|prerelease |  |  |
| `--checks` | object |  | Required checks run against the code in the Draft. Generated checks and customer commands share one reproducible workflow; repository_required names existing repository checks. Supplying checks replaces all settings. Omitted generated restores build, package, and public_entrypoint; omitted repository_required and customer restore empty lists. An empty object restores these defaults. An empty array clears the corresponding list. |
| `--config` | json |  | Replaces the complete stored override object. Send null or an empty object to resume Project inheritance. Effective values merge over Project.config; GraphQL settings belong to the Spec. |
| `--if-match` | string |  | ETag from a preceding response. The write applies only if the resource still has that version; otherwise it returns 412 precondition_failed without changes. Omit to write the current version. See https://typeship.dev/docs/typeship-api#conditional-writes. |
| `--idempotency-key` | string |  | Identifies one logical write for 24 hours. The key is scoped to the authenticated organization and operation; generation without an organization uses a hashed network identity. Retrying the same method, path, query, If-Match header, and JSON body replays the original response. Reusing the key with changed intent returns 409. After expiry the key starts a new write. |

### typeship targets delete <target_id>

DELETE /targets/{target_id}: Delete a Target (destructive: needs --force)

| flag | type | required | description |
| --- | --- | --- | --- |
| `--if-match` | string |  | ETag from a preceding response. The write applies only if the resource still has that version; otherwise it returns 412 precondition_failed without changes. Omit to write the current version. See https://typeship.dev/docs/typeship-api#conditional-writes. |

### typeship targets adopt <target_id>

POST /targets/{target_id}/adopt: Adopt a package release (needs --force)

| flag | type | required | description |
| --- | --- | --- | --- |
| `--body-version` | string | yes | Exact already-published package version to make the latest release. |
| `--tag` | string | yes | Immutable repository tag containing the matching package source. |
| `--idempotency-key` | string |  | Identifies one logical write for 24 hours. The key is scoped to the authenticated organization and operation; generation without an organization uses a hashed network identity. Retrying the same method, path, query, If-Match header, and JSON body replays the original response. Reusing the key with changed intent returns 409. After expiry the key starts a new write. |

## deliveries

### typeship deliveries create

POST /deliveries: Create a Delivery

| flag | type | required | description |
| --- | --- | --- | --- |
| `--idempotency-key` | string |  | Identifies one logical write for 24 hours. The key is scoped to the authenticated organization and operation; generation without an organization uses a hashed network identity. Retrying the same method, path, query, If-Match header, and JSON body replays the original response. Reusing the key with changed intent returns 409. After expiry the key starts a new write. |

### typeship deliveries list

GET /deliveries: List Deliveries

| flag | type | required | description |
| --- | --- | --- | --- |
| `--limit` | number |  | Maximum number of resources to return. Omit for 20; otherwise supply base-10 digits representing an integer from 1 to 100. Empty, malformed, or out-of-range values return 400 input_invalid. List query parameters must appear only once; repeated or unrecognized parameters return 400 query_param_invalid. Default: 20. |
| `--cursor` | string |  | Opaque cursor from the preceding page's next_cursor. Valid only for the same organization, operation, filters, and ordering that issued it. Omit to start at the first page. Empty or malformed cursors, and cursors issued for different filters, return 400 cursor_invalid; start again from the first page. Repeated cursors return 400 query_param_invalid. The page limit may change between requests. |
| `--project-id` | string |  | Unique identifier for a project. Accepts an ID or an exact name (resolved via projects_list). IDs come from projects_list. |
| `--status` | enum |  | Only Deliveries with this status. |
| `--type` | repository\|hosted_mcp |  | Only Deliveries of this type. |
| `--target-id` | string |  | Stable identifier for one configured generated product. Accepts an ID or an exact name (resolved via targets_list). IDs come from targets_list. |

### typeship deliveries get <delivery_id>

GET /deliveries/{delivery_id}: Get a Delivery

### typeship deliveries update <delivery_id>

PATCH /deliveries/{delivery_id}: Update a Delivery

| flag | type | required | description |
| --- | --- | --- | --- |
| `--repository` | object | yes |  |
| `--if-match` | string |  | ETag from a preceding response. The write applies only if the resource still has that version; otherwise it returns 412 precondition_failed without changes. Omit to write the current version. See https://typeship.dev/docs/typeship-api#conditional-writes. |
| `--idempotency-key` | string |  | Identifies one logical write for 24 hours. The key is scoped to the authenticated organization and operation; generation without an organization uses a hashed network identity. Retrying the same method, path, query, If-Match header, and JSON body replays the original response. Reusing the key with changed intent returns 409. After expiry the key starts a new write. |

### typeship deliveries delete <delivery_id>

DELETE /deliveries/{delivery_id}: Delete a Delivery (destructive: needs --force)

| flag | type | required | description |
| --- | --- | --- | --- |
| `--if-match` | string |  | ETag from a preceding response. The write applies only if the resource still has that version; otherwise it returns 412 precondition_failed without changes. Omit to write the current version. See https://typeship.dev/docs/typeship-api#conditional-writes. |

## generations

### typeship generations get <generation_id>

GET /generations/{generation_id}: Get a Generation

### typeship generations list

GET /generations: List Generations

| flag | type | required | description |
| --- | --- | --- | --- |
| `--limit` | number |  | Maximum number of resources to return. Omit for 20; otherwise supply base-10 digits representing an integer from 1 to 100. Empty, malformed, or out-of-range values return 400 input_invalid. List query parameters must appear only once; repeated or unrecognized parameters return 400 query_param_invalid. Default: 20. |
| `--cursor` | string |  | Opaque cursor from the preceding page's next_cursor. Valid only for the same organization, operation, filters, and ordering that issued it. Omit to start at the first page. Empty or malformed cursors, and cursors issued for different filters, return 400 cursor_invalid; start again from the first page. Repeated cursors return 400 query_param_invalid. The page limit may change between requests. |
| `--project-id` | string |  | Unique identifier for a project. Accepts an ID or an exact name (resolved via projects_list). IDs come from projects_list. |
| `--target-id` | string |  | Stable identifier for one configured generated product. Accepts an ID or an exact name (resolved via targets_list). IDs come from targets_list. |
| `--status` | enum |  | A Generation moves from queued to running, then completes when its files are saved or fails. Whether the package compiles is in build. Delivery and Draft status are separate. |
| `--type` | enum |  | Package type selected by a Target. Several Targets may use the same type. The CLI is a self-contained command-line package and requires no SDK Target. |
| `--trigger` | enum |  | Only Generations started this way. |

## generations files

### typeship generations files list <generation_id>

GET /generations/{generation_id}/files: List a Generation's files

| flag | type | required | description |
| --- | --- | --- | --- |
| `--limit` | number |  | Maximum number of resources to return. Omit for 20; otherwise supply base-10 digits representing an integer from 1 to 100. Empty, malformed, or out-of-range values return 400 input_invalid. List query parameters must appear only once; repeated or unrecognized parameters return 400 query_param_invalid. Default: 20. |
| `--cursor` | string |  | Opaque cursor from the preceding page's next_cursor. Valid only for the same organization, operation, filters, and ordering that issued it. Omit to start at the first page. Empty or malformed cursors, and cursors issued for different filters, return 400 cursor_invalid; start again from the first page. Repeated cursors return 400 query_param_invalid. The page limit may change between requests. |

## authentication-checks

### typeship authentication-checks list

GET /authentication-checks: List authentication checks

| flag | type | required | description |
| --- | --- | --- | --- |
| `--limit` | number |  | Maximum number of resources to return. Omit for 20; otherwise supply base-10 digits representing an integer from 1 to 100. Empty, malformed, or out-of-range values return 400 input_invalid. List query parameters must appear only once; repeated or unrecognized parameters return 400 query_param_invalid. Default: 20. |
| `--cursor` | string |  | Opaque cursor from the preceding page's next_cursor. Valid only for the same organization, operation, filters, and ordering that issued it. Omit to start at the first page. Empty or malformed cursors, and cursors issued for different filters, return 400 cursor_invalid; start again from the first page. Repeated cursors return 400 query_param_invalid. The page limit may change between requests. |
| `--project-id` | string |  | Unique identifier for a project. Accepts an ID or an exact name (resolved via projects_list). IDs come from projects_list. |
| `--target-id` | string |  | Stable identifier for one configured generated product. Accepts an ID or an exact name (resolved via targets_list). IDs come from targets_list. |
| `--status` | running\|passed\|failed |  | Only checks with this status. |
| `--type` | credentials\|browser |  | Only checks of this type. |

### typeship authentication-checks create

POST /authentication-checks: Check a Target's authentication

| flag | type | required | description |
| --- | --- | --- | --- |
| `--target-id` | string | yes | Stable identifier for one configured generated product. Accepts an ID or an exact name (resolved via targets_list). IDs come from targets_list. |
| `--environment` | string |  | A declared API environment. Omit for the default API. |
| `--type` | credentials\|browser | yes |  |
| `--expectations` | object[] | yes | The identity to confirm, each type once. |
| `--body-credentials` | object |  | Required for credentials checks and refused for browser checks. Keyed by the security scheme names in the Target's authentication; a basic scheme takes username and password. Typeship never stores them. |

### typeship authentication-checks get <authentication_check_id>

GET /authentication-checks/{authentication_check_id}: Get an authentication check

## hosted-origins

### typeship hosted-origins list

GET /hosted-origins: List hosted origins

| flag | type | required | description |
| --- | --- | --- | --- |
| `--limit` | number |  | Maximum number of resources to return. Omit for 20; otherwise supply base-10 digits representing an integer from 1 to 100. Empty, malformed, or out-of-range values return 400 input_invalid. List query parameters must appear only once; repeated or unrecognized parameters return 400 query_param_invalid. Default: 20. |
| `--cursor` | string |  | Opaque cursor from the preceding page's next_cursor. Valid only for the same organization, operation, filters, and ordering that issued it. Omit to start at the first page. Empty or malformed cursors, and cursors issued for different filters, return 400 cursor_invalid; start again from the first page. Repeated cursors return 400 query_param_invalid. The page limit may change between requests. |
| `--project-id` | string |  | Unique identifier for a project. Accepts an ID or an exact name (resolved via projects_list). IDs come from projects_list. |
| `--status` | active\|action_required |  | Only origins with this status. |
| `--type` | api\|issuer |  | Only origins of this type. |

### typeship hosted-origins get <hosted_origin_id>

GET /hosted-origins/{hosted_origin_id}: Get a hosted origin

### typeship hosted-origins verify <hosted_origin_id>

POST /hosted-origins/{hosted_origin_id}/verify: Verify a hosted origin

## drafts

### typeship drafts list

GET /drafts: List Drafts

| flag | type | required | description |
| --- | --- | --- | --- |
| `--limit` | number |  | Maximum number of resources to return. Omit for 20; otherwise supply base-10 digits representing an integer from 1 to 100. Empty, malformed, or out-of-range values return 400 input_invalid. List query parameters must appear only once; repeated or unrecognized parameters return 400 query_param_invalid. Default: 20. |
| `--cursor` | string |  | Opaque cursor from the preceding page's next_cursor. Valid only for the same organization, operation, filters, and ordering that issued it. Omit to start at the first page. Empty or malformed cursors, and cursors issued for different filters, return 400 cursor_invalid; start again from the first page. Repeated cursors return 400 query_param_invalid. The page limit may change between requests. |
| `--project-id` | string |  | Unique identifier for a project. Accepts an ID or an exact name (resolved via projects_list). IDs come from projects_list. |
| `--target-id` | string |  | Stable identifier for one configured generated product. Accepts an ID or an exact name (resolved via targets_list). IDs come from targets_list. |
| `--status` | enum |  | idle: nothing is in progress; generate the Target to start or update its Draft. It has no generated change yet, or settings changed after it was generated and its pull request is still open. running: Typeship is generating, carrying repository edits forward, applying decisions, or checking the Draft; retrieve it again. action_required: use the typed reason to find the customer's next action. ready: required checks passed on head_sha; merge the pull request. merged: the pull request merged and the Draft is final; retrieve the Target for the draft_id of its next Draft. |

### typeship drafts get <draft_id>

GET /drafts/{draft_id}: Get a Draft

| flag | type | required | description |
| --- | --- | --- | --- |
| `--include` | enum[] |  | Add related data to the response, comma-separated. changelog adds changes.changelog. history_recovery adds history_recovery, the inputs for recoverDraft. |

### typeship drafts update <draft_id>

PATCH /drafts/{draft_id}: Update a Draft

| flag | type | required | description |
| --- | --- | --- | --- |
| `--version-next` | string | yes | Exact SemVer, or null to return to automatic selection. |
| `--if-match` | string |  | ETag from a preceding response. The write applies only if the resource still has that version; otherwise it returns 412 precondition_failed without changes. Omit to write the current version. See https://typeship.dev/docs/typeship-api#conditional-writes. |
| `--idempotency-key` | string |  | Identifies one logical write for 24 hours. The key is scoped to the authenticated organization and operation; generation without an organization uses a hashed network identity. Retrying the same method, path, query, If-Match header, and JSON body replays the original response. Reusing the key with changed intent returns 409. After expiry the key starts a new write. |

### typeship drafts resolve <draft_id>

POST /drafts/{draft_id}/resolve: Resolve Draft conflicts (destructive: needs --force)

| flag | type | required | description |
| --- | --- | --- | --- |
| `--expected-head-sha` | string | yes | A full Git commit SHA. Uppercase letters are accepted and compared as lowercase. |
| `--resolutions` | json[] | yes | Unique current conflict or customized paths. Choose generated to discard a customization, including a Draft-only file. Final file content must total at most 2 MiB. Decisions apply together or not at all. |

### typeship drafts recover <draft_id>

POST /drafts/{draft_id}/recover: Recover a Draft's history (needs --force)

| flag | type | required | description |
| --- | --- | --- | --- |
| `--expected-default-sha` | string | yes | A full Git commit SHA. Uppercase letters are accepted and compared as lowercase. |
| `--expected-head-sha` | json | yes | The Draft's history_recovery.head_sha; null when the Draft branch is absent. |

## drafts files

### typeship drafts files list <draft_id>

GET /drafts/{draft_id}/files: List a Draft's files

| flag | type | required | description |
| --- | --- | --- | --- |
| `--filter` | enum |  | conflicted: conflicts only. customized: files that differ from the last merged package. history: files affected by a default-branch history rewrite. Omit for conflicted and customized files. |
| `--limit` | number |  | Maximum number of resources to return. Omit for 20; otherwise supply base-10 digits representing an integer from 1 to 100. Empty, malformed, or out-of-range values return 400 input_invalid. List query parameters must appear only once; repeated or unrecognized parameters return 400 query_param_invalid. Default: 20. |
| `--cursor` | string |  | Opaque cursor from the preceding page's next_cursor. Valid only for the same organization, operation, filters, and ordering that issued it. Omit to start at the first page. Empty or malformed cursors, and cursors issued for different filters, return 400 cursor_invalid; start again from the first page. Repeated cursors return 400 query_param_invalid. The page limit may change between requests. |

## releases

### typeship releases list

GET /releases: List Releases

| flag | type | required | description |
| --- | --- | --- | --- |
| `--limit` | number |  | Maximum number of resources to return. Omit for 20; otherwise supply base-10 digits representing an integer from 1 to 100. Empty, malformed, or out-of-range values return 400 input_invalid. List query parameters must appear only once; repeated or unrecognized parameters return 400 query_param_invalid. Default: 20. |
| `--cursor` | string |  | Opaque cursor from the preceding page's next_cursor. Valid only for the same organization, operation, filters, and ordering that issued it. Omit to start at the first page. Empty or malformed cursors, and cursors issued for different filters, return 400 cursor_invalid; start again from the first page. Repeated cursors return 400 query_param_invalid. The page limit may change between requests. |
| `--project-id` | string |  | Unique identifier for a project. Accepts an ID or an exact name (resolved via projects_list). IDs come from projects_list. |
| `--release-channel` | stable\|prerelease |  | Only Releases on this channel. |
| `--target-id` | string |  | Stable identifier for one configured generated product. Accepts an ID or an exact name (resolved via targets_list). IDs come from targets_list. |

### typeship releases get <release_id>

GET /releases/{release_id}: Get a Release

### typeship releases retry <release_id>

POST /releases/{release_id}/retry: Retry publishing a Release (needs --force)

| flag | type | required | description |
| --- | --- | --- | --- |
| `--idempotency-key` | string |  | Identifies one logical write for 24 hours. The key is scoped to the authenticated organization and operation; generation without an organization uses a hashed network identity. Retrying the same method, path, query, If-Match header, and JSON body replays the original response. Reusing the key with changed intent returns 409. After expiry the key starts a new write. |

## files

### typeship files get <file_id>

GET /files/{file_id}: Get a File

| flag | type | required | description |
| --- | --- | --- | --- |
| `--cursor` | string |  | next_cursor from the preceding chunk of this file. |
| `--package-token` | string |  | The token createPackage returned. Reads that one Package and its files without an API key until the Package expires. Not needed with an API key from the organization that created it. |

## packages

### typeship packages create

POST /packages: Create a Package

| flag | type | required | description |
| --- | --- | --- | --- |
| `--type` | enum | yes | Package type selected by a Target. Several Targets may use the same type. The CLI is a self-contained command-line package and requires no SDK Target. |
| `--source` | json | yes | Where a Spec comes from. Packages take `url` or `inline`; Projects take `url` or `repository`, because a Project fetches its Spec again on every refresh. |
| `--identity` | object |  | Registry identity for the package, with the same field names as a repository Delivery. Omit it to use the defaults derived from the Spec. |
| `--config` | object |  | Everything Typeship needs beyond the Spec, in one object: generation customization (globals, retries, pagination, naming, readme) and how the generated tooling behaves (cli, mcp, package, docs_url). Plain configuration. Typeship never requires vendor extensions inside the Spec itself. One-shot generation also accepts GraphQL settings here; stored projects keep those settings on their Spec. |
| `--idempotency-key` | string |  | Identifies one logical write for 24 hours. The key is scoped to the authenticated organization and operation; generation without an organization uses a hashed network identity. Retrying the same method, path, query, If-Match header, and JSON body replays the original response. Reusing the key with changed intent returns 409. After expiry the key starts a new write. |

### typeship packages get <package_id>

GET /packages/{package_id}: Get a Package

| flag | type | required | description |
| --- | --- | --- | --- |
| `--package-token` | string |  | The token createPackage returned. Reads that one Package and its files without an API key until the Package expires. Not needed with an API key from the organization that created it. |

### typeship packages download <package_id>

GET /packages/{package_id}/download: Download a Package

| flag | type | required | description |
| --- | --- | --- | --- |
| `--package-token` | string |  | The token createPackage returned. Reads that one Package and its files without an API key until the Package expires. Not needed with an API key from the organization that created it. |

## packages files

### typeship packages files list <package_id>

GET /packages/{package_id}/files: List a Package's files

| flag | type | required | description |
| --- | --- | --- | --- |
| `--limit` | number |  | Maximum number of resources to return. Omit for 20; otherwise supply base-10 digits representing an integer from 1 to 100. Empty, malformed, or out-of-range values return 400 input_invalid. List query parameters must appear only once; repeated or unrecognized parameters return 400 query_param_invalid. Default: 20. |
| `--cursor` | string |  | Opaque cursor from the preceding page's next_cursor. Valid only for the same organization, operation, filters, and ordering that issued it. Omit to start at the first page. Empty or malformed cursors, and cursors issued for different filters, return 400 cursor_invalid; start again from the first page. Repeated cursors return 400 query_param_invalid. The page limit may change between requests. |
| `--package-token` | string |  | The token createPackage returned. Reads that one Package and its files without an API key until the Package expires. Not needed with an API key from the organization that created it. |

## organization

### typeship organization get

GET /organization: Get the Organization

## repositories

### typeship repositories list

GET /repositories: List repositories

| flag | type | required | description |
| --- | --- | --- | --- |
| `--limit` | number |  | Maximum number of resources to return. Omit for 20; otherwise supply base-10 digits representing an integer from 1 to 100. Empty, malformed, or out-of-range values return 400 input_invalid. List query parameters must appear only once; repeated or unrecognized parameters return 400 query_param_invalid. Default: 20. |
| `--cursor` | string |  | Opaque cursor from the preceding page's next_cursor. Valid only for the same organization, operation, filters, and ordering that issued it. Omit to start at the first page. Empty or malformed cursors, and cursors issued for different filters, return 400 cursor_invalid; start again from the first page. Repeated cursors return 400 query_param_invalid. The page limit may change between requests. |

## api-keys

### typeship api-keys list

GET /api-keys: List API keys

| flag | type | required | description |
| --- | --- | --- | --- |
| `--limit` | number |  | Maximum number of resources to return. Omit for 20; otherwise supply base-10 digits representing an integer from 1 to 100. Empty, malformed, or out-of-range values return 400 input_invalid. List query parameters must appear only once; repeated or unrecognized parameters return 400 query_param_invalid. Default: 20. |
| `--cursor` | string |  | Opaque cursor from the preceding page's next_cursor. Valid only for the same organization, operation, filters, and ordering that issued it. Omit to start at the first page. Empty or malformed cursors, and cursors issued for different filters, return 400 cursor_invalid; start again from the first page. Repeated cursors return 400 query_param_invalid. The page limit may change between requests. |
| `--status` | active\|revoked |  | Only keys with this status. |

### typeship api-keys create

POST /api-keys: Create an API key (needs --force)

| flag | type | required | description |
| --- | --- | --- | --- |
| `--name` | string | yes | Where the key will be used. It must differ from the names of the organization's other keys, including revoked ones. Leading and trailing spaces are removed. |

### typeship api-keys get <api_key_id>

GET /api-keys/{api_key_id}: Get an API key

### typeship api-keys revoke <api_key_id>

POST /api-keys/{api_key_id}/revoke: Revoke an API key (destructive: needs --force)

| flag | type | required | description |
| --- | --- | --- | --- |
| `--if-match` | string |  | ETag from a preceding response. The write applies only if the resource still has that version; otherwise it returns 412 precondition_failed without changes. Omit to write the current version. See https://typeship.dev/docs/typeship-api#conditional-writes. |

## Built-ins

`typeship api`, `typeship login`, `typeship logout`, `typeship whoami`, `typeship config`, `typeship mcp`, `typeship docs`, `typeship upgrade`, `typeship feedback`, `typeship completion`, `typeship help`, `typeship version`, `typeship init`, `typeship agent-guide`, `typeship auth`, `typeship doctor`
