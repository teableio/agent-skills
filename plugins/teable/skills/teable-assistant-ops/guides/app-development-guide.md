# Local App Development Guide

Use local development when the user wants to edit app code with external tools. For prompt-driven changes use [App Builder](app-builder-guide.md); for inspection alone use `app get-code`, whose snapshot is not a pushable checkout.

For a cloned Project database, supported app commands can target it with `--local`; this is separate from merely having app source on disk. See [Local Database Sync](db-guide.md) before mixing app-code and database sync.

## Checkout → sync → edit → save

1. Check `app list` before creating anything. Use `app init` for a new app or `app clone` for an existing app. Both require project Owner/Creator editing/create permission and a deployment with a git registry; choose an empty or absent target directory. Cloning an app never generated before first creates scaffold version 1. For a new checkout, choose the requested app framework with `app init --framework`; otherwise use the default Next.js scaffold.
2. Read the checkout's `AGENTS.md` and `CLAUDE.md`, then install dependencies and start local development (`pnpm install && pnpm dev`). The checkout includes `.env`, `teable.md`, schema files, and the `teable` remote; protect credentials from logs and version control.
3. Run `app pull` before starting work to bring in code, instructions, env and table context. For table/field changes alone, use `app schema` before coding against stale metadata: it refreshes only `schema/*.json` and `teable.md`, without touching git, instructions or env. Use `app schema --check` for a report without writes. Review schema deltas and pending named-query repairs before editing reads; see [query repair workflow](data-query-guide.md#schema-changes-and-repairs).
4. Edit only app-owned files. Use `app push` to save a new version and refresh the preview. A message commits uncommitted changes and becomes the user-facing version description; without a message, commit the working tree first. Describe the visible result, not implementation trivia.
5. Publishing is separate: use `app publish --wait` only when requested, then report the final result/public URL. Progress goes to stderr, final JSON to stdout.

App checkouts carry project binding in `.teable/app.json`. Publish, versions and rollback can infer the app from the enclosing checkout; pass an explicit app ID when targeting another app.

## Testing protected pages locally

With the dev server running, use `app signin` rather than changing login code or disabling access rules. The one-time link grants a development-only, non-renewing one-hour session; rerun when it expires. Only localhost URLs are accepted. To test another user's experience, select an existing user with `--user`; app access rules still apply.

Signing in as yourself can create a **real user-table record** if your Teable account email is absent, triggering that table's automations. Check this side effect before proceeding. For HTTP checks, use `app signin --no-open`, follow the returned link with a cookie-preserving client, then reuse those cookies for protected pages. Treat the link and cookies as credentials.

## Recovery and safety

| Situation | Action |
|-----------|--------|
| Pull stops with `diverged` | Rebase onto `teable/main`, resolve conflicts, then pull again; do not overwrite remote work |
| Push says repository moved ahead | Pull and reconcile before pushing |
| Push succeeds with `schemaChanges` | Run `app schema`, review affected reads/code and query repairs; a successful push does not prove schema compatibility |
| Push detects locked/platform-owned files | Revert those changes; the platform rewrites them |
| Push reports `repositorySizeWarning` | Run `app version-usage`; move large files out of the repository or review old versions before the repository limit blocks pushes |
| Env files or `.teable/cli` tracked or touched by outgoing commits | Remove secrets from the outgoing history, not just the working tree; do not bypass the check |
| Query lint fails | Fix the manifest; `--skip-lint` skips only local lint, not server validation |
| Need an earlier app state | Inspect `app versions`, confirm the target, then `app rollback`; it creates a new version without rewriting history |

Rollback changes Teable, not the local checkout. Pull afterwards, including after a backend query repair creates a new version. Do not assume rollback publishes the restored code.

## Repository history and payments

When pushes warn that the app repository is near its size limit, run `app version-usage` first. Choose a safe `fromVersion` that retains the current and published versions, then obtain explicit confirmation before `app prune-versions`: pruning cuts git history irreversibly and deleted versions cannot be rolled back to. Do not prune before checking whether the app is synchronized with GitHub.

For payment-enabled apps, inspect readiness with `app stripe-status`. Use `app stripe-setup` for preview payments only; it is safe to repeat but the business country cannot be changed later. Run `app stripe-publish-live` only on an explicit request after setup is complete: it enables real payments and publishes the current app. Follow its deployment/status guidance before reporting success.
