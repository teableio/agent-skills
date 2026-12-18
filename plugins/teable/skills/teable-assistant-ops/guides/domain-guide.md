# Effect Domain Guide

Use `domain` (CLI 0.6.60 or later) when a declarative Effect Domain model should drive Project schema, business stories and typed application code. For isolated table/record edits, keep using the ordinary data commands; do not introduce a model just for a one-off change.

## Model → validate → review → reconcile

1. Inspect the workspace's existing domain source and bindings before authoring. For an existing live Project without a model, start with `domain introspect` into a new source file, then review it rather than overwriting existing source. CLI help does not define the Effect Domain authoring API; use the workspace's supplied library/docs, not guessed TypeScript constructs.
2. Run `domain check` offline, then `domain story` to exercise declared business stories. Memory mode is the quick default; use PGlite when database-backed acceptance matters and retain a report for review. Passing stories is not live authorization/schema verification.
3. Run `domain plan` against the previous `teable/domain.bindings.json`. Preserve bindings between runs; review additions, removals, relations and seed effects before applying. Inspect live drift with `domain pull` too: a bindings diff alone is not proof the UI has not changed.
4. Choose the write scope deliberately: `domain apply` provisions/evolves resources without target code generation; `domain sync` also typechecks, checks stories and generates code. Target an existing Project explicitly, or use a chosen space to create one. Review all declared resources, not just tables: auth, workflows, routines, Query Library assets, folders, dashboards and Authority roles may also sync.
5. Use `domain generate` separately when only typed code needs regeneration from existing bindings. Choose `nextjs` for Next.js integration or `standalone` for a standalone bridge. Review generated changes before saving app code; run `domain verify` against live bound tables, views and queries before reporting completion.

## Evolution and safety

| Pitfall | Safer decision |
|---------|----------------|
| Removed entities use the default `destroy` policy | Decide retention before planning/applying; use `--on-delete retain` consistently when removals must preserve resources. Obtain explicit approval before `--allow-breaking` permits field/table deletions |
| Treating sync as schema-only | `--schema-only` skips codegen, **not seeds**. Use `--skip-seed` when seed insertion is outside the approved scope; `--reseed` can reinsert previously seeded rows |
| Unrelated declared resources would change | Use the relevant skip controls to bound reconciliation; do not use `--skip-preflight` to bypass unresolved credential/integration readiness |
| Auth or role changes affect access | Verify the intended app ID before syncing AuthN; inspect Authority effects before applying. `--prune-authority` deletes unmanaged roles absent from the model and needs separate approval |
| Existing pages must stay intact | Pages declared in the model enable route stubs by default; use `--no-page-stubs` when generating into an established UI, then review the diff |
| Reusing external tables | Resolve and confirm external Project/table IDs before mounting; keep the same mounts in plan and apply/sync |
| Adopting UI drift | Inspect `domain pull` first; `--adopt` writes changes/conflicts into `domain.ts`. Preserve the source and review the resulting edits before another sync |
| Verification with `--no-live` passes | This does not establish live table, view or query health |

## Execute declared operations

Use `domain call` only with operation names and input contracts from the workspace's `teable/domain.tools.json`. Point it at the intended output directory and confirm the bound Project; an explicit Project override must be deliberate. A typed command can write live data: inspect its semantics and obtain approval as needed. Do not guess operation names, assume calls are read-only, or substitute SQL after a failure.

Domain reconciliation is separate from [database clone sync](db-guide.md) and [app-code save/publish](app-development-guide.md); generating code does not publish an app.
