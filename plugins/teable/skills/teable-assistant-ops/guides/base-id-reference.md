# --base-id Reference

`--base-id` selects a Teable Project (API resource `base`, ID prefix `bse`) and can be pre-configured via `teable config`. When the user explicitly provides a project ID, pass it with `-b` / `--base-id` to the commands below.

Commands that accept it show `-b, --base-id <baseId>` in their options. The tables below summarize project-scoped entries; use installed help for exact requirements.

Use `teable link bseXXXX` to bind a working directory. Without an ID, `teable link` lists accessible projects, newest activity first; narrow candidates with search. Resolution is explicit flag → directory/parent binding → user config. App init/clone checkouts carry their own binding in `.teable/app.json`; do not bind a directory to an arbitrary project just to silence an error.

## Commands that accept --base-id

<a id="base-management"></a>

### Project Management

| Command | Also requires |
|---------|---------------|
| `base get/update/delete` | — |

`base list/create` are space-scoped or unscoped and do not use project context. `base list` returns one page: follow `nextOffset` while `hasMore` is true; use name/ID search before concluding a project is absent (default 50, maximum 100 per page). Before `base delete`, verify the ID; deletion moves the project to trash.

### Data Query

| Command | Also requires |
|---------|---------------|
| `table get` | — |
| `field get`, `record get`, `view get` | `--table-id` |
| `sql-query` | `--sql` |
| `field ai-docs`, `get-collaborators` | — |

### Local Database and Saved Queries

`db clone` accepts a positional Project ID or `--base-id`; database sync operations select the clone with `--dir`. Remote revision comparisons (`db diff --from <revision> --to <revision>`) and `db rollback` can target a Project with `--base-id` or use workspace context via `--dir`. This is distinct from ordinary commands' `--local` targeting; see [Local Database Sync](db-guide.md).

For Effect Domain, offline `domain check/story/generate` need no Project context. `domain plan/apply/sync/verify/introspect/pull/call` accept `--base-id`; apply/sync can create a Project in a selected space instead, and call can override the bindings' Project. Confirm the target rather than assuming every domain command uses ordinary context resolution; see [Effect Domain](domain-guide.md).

All `query library` operations require `--base-id`. `query validate/generate` also accept it to resolve library references; do not confuse that Project context with inline execution's observability name. See [Saved Query Library](query-library-guide.md).

### CRUD

| Command | Also requires |
|---------|---------------|
| `table create` | — |
| `table update/delete` | `--table-id` |
| `field create` | `--table-id` |
| `field update/delete` | `--table-id`, `--field-id` |
| `record create/update/delete` | `--table-id` |
| `view create` | `--table-id` |
| `view update/delete` | `--view-id` |

### Node & Folder

| Command | Also requires |
|---------|---------------|
| `get-node-tree` | — |
| `folder create` | `--name` |
| `folder update` | `--folder-id`, `--name` |
| `folder delete` | `--folder-id` |
| `folder move` | `--node-id` |

### AI / App

| Command | Also requires |
|---------|---------------|
| `field ai-fill` | `--table-id`, `--field-id` |
| `app list/create/update` | — |
| `app get-code/delete/status/unpublish` | `--app-id` |
| `app init` | `--name` |
| `app clone` | `--app-id` |
| `app pull/push/schema/signin` | local checkout |
| `app publish/versions` | app ID or enclosing checkout |
| `app rollback` | target version and app ID or enclosing checkout |
| `app version-usage/prune-versions` | app ID or enclosing checkout; pruning needs a reviewed cutoff |
| `app stripe-setup/stripe-status/stripe-publish-live` | intended app ID; see [Stripe payments](stripe-guide.md) |
| `app login-config/ai-enable` | `--app-id` |
| `app ai-docs` | — |

### Artifacts

| Command | Also requires |
|---------|---------------|
| `artifact list` | — |
| `artifact create` | `--file`, `--name` |

`artifact list` accepts optional project context; omit it to search across all projects. `artifact update/get/share` target an artifact ID directly and do not accept `--base-id`.

### Media

| Command | Also requires |
|---------|---------------|
| `media generate` | `--prompt` or `--input` |
| `media get/cancel` | `--id` |

### Authority

| Command | Also requires |
|---------|---------------|
| `authority get/export/enable/disable/role-list` | — |
| `authority diff/apply` | `--file` |
| `authority role-get/role-delete/role-duplicate` | `--role-id` |

### Automation

| Command | Also requires |
|---------|---------------|
| `automation list` | — |
| `automation get/get-runs/get-run` | `--workflow-id` |
| `automation setup-trigger` | `--trigger-type` |
| `automation activate/test-node/delete-node` | `--workflow-id`, `--node-id` (except activate) |
| `automation generate-script/generate-flowchart/get-script-input` | `--workflow-id`, `--action-id` |

### Routines

| Command | Also requires |
|---------|---------------|
| `routine create/list` | — |
| `routine get/update/activate/deactivate/delete/run-now/get-runs` | `--routine-id` |
| `routine get-run` | `--routine-id`, `--run-id` |

### Advanced

| Command | Also requires |
|---------|---------------|
| `search-api` | `--query` |
| `call-api` | `--method`, `--url` |
| `import file` | file, attachment token, inline data, or stdin; omit target flags to analyze |
| `scrape search` | platform or relevance search inputs |
| `scrape inspect` | `--endpoint-id` |
| `scrape run` | `--endpoint-id`, `--input` |
| `scrape status` | `--job-id` |
| `query repairs` | optional app/repair ID |
| `query repair-apply/repair-dismiss` | `--repair-id` |
| `template install/status/extract/check/submit/guide/guide-save` | see [Template Guide](template-guide.md) |
| `send-email` | `--subject`, `--body`, `--to`/`--bcc` |
| `usage` | —; selects the Project's whole space, not Project-only usage |
| `feedback` | `--type`, `--content`; Project association is optional |
| `import airtable` | `--airtable-base-id` + `--space-id`/`--base-name` (new project) — note: `--base-id` here is an **optional import target** (no `-b` short flag), not the usual configured Teable project |
| `import google-sheet` | `--spreadsheet-id` + `--space-id`/`--base-name` (new project) — `--base-id` is an optional existing import target, not project context |
| `tools list` | — |
| `get-doc` | topic as positional argument or `--topic`; Project context only for project-scoped topics |

## Commands that do NOT need --base-id

`auth` / `auth status`, `config`, `base list/create`, `artifact update/get/share`, `upload-attachment`, `import status`, `field ai-status`, `record count/stats`, `integration list/search/connect/get-token`, `link`, `operation capabilities/preview`, `template search`, `query execute/inline/explain`, offline `query schema/manifest-schema/validate/generate/lint/deps/coverage`, `env list/set/update/delete`, `secret list/set/grant/revoke/delete`
