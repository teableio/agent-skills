# Domain Development Guide

Use `domain` when an Effect Domain model is the source of truth for a Teable project and generated application code. It keeps schema, stories, seeds, bindings, and the selected remote bridge aligned; it is not a replacement for ordinary table CRUD.

## Workflow

1. Run `domain check` early to compile and lint the model and its stories without touching Teable.
2. Use `domain plan` to review the difference from `teable/domain.bindings.json` before provisioning. Treat destructive changes as a separate approval: `domain apply` and `domain sync` can delete fields or tables when allowed.
3. Use `domain apply` for schema/seeds and `domain generate` for target code independently. Use `domain sync` when the complete typecheck → stories → provision → seed → codegen workflow is wanted.
4. Use `domain verify` after provisioning or code generation to check live bindings, Kanban configuration, and optional query parameters. Use `domain pull` to inspect live/UI drift; pass `--adopt` only when reviewed safe UI changes should become source changes.
5. Use `domain introspect` to bootstrap a declarative source from an existing project. Review the generated file rather than treating it as a complete domain design.
6. Use `domain call` only for operations declared in `teable/domain.tools.json`; it is a typed project operation, not an arbitrary API executor.

Keep generated bindings/manifests and target bridge output under the chosen output directory. For repeatable CI or local development, prefer `--schema-only` when schema and seeds are needed but target code generation is not. Use `--allow-breaking` only after reviewing the plan; choose `--on-delete retain` when removed source entities must remain remotely.

### Typical sequence

```bash
teable domain check ./domain.ts
teable domain plan ./domain.ts --bindings teable/domain.bindings.json
teable domain apply ./domain.ts --out .
teable domain verify ./domain.ts --out .
teable domain generate ./domain.ts --target nextjs --out .
```

`domain sync` combines these stages and can create a project when given a space and project name instead of a project ID. Seed insertion is idempotent by default; use `--reseed` only when deliberately re-inserting seed rows. Auth, workflows, routines, query-library assets, folders, dashboards, integrations/secrets preflight, and authority roles are synchronized when present in the model; use the corresponding `--skip-*` option when that ownership should remain outside the domain workflow.
