---
name: py23-module-migration
description: Execute a focused Python 2 to 3 migration for one module or small module set. Use when porting syntax, handling bytes versus text issues, or upgrading Twisted-adjacent Python code with tests first.
disable-model-invocation: true
---

# Python 2 to 3 Module Migration

Migrate only the requested module or tightly related module set.

## Required context

Before changing code, read:

- [../../CLAUDE.md](../../CLAUDE.md)
- [../legacy-service-context/runtime-matrix.md](../legacy-service-context/runtime-matrix.md)
- [../legacy-service-context/migration-boundaries.md](../legacy-service-context/migration-boundaries.md)
- [checklist.md](checklist.md)

If the module affects HTTP behavior, also read [../legacy-service-context/api-contract.md](../legacy-service-context/api-contract.md).

## Workflow

1. Confirm the exact module scope.
2. Identify the current tests that exercise this module.
3. Add or update tests first to lock in existing behavior.
4. Port only the minimum code required for Python 3 compatibility.
5. Treat text and bytes boundaries as explicit migration work, not incidental cleanup.
6. Preserve public behavior and internal Twisted lifecycle expectations.
7. Run the smallest relevant test slice, then the broader suite required by the touched seam.
8. Stop and report blockers if a missing project fact would force guesswork.

## Execution rules

- Prefer small, reviewable changes.
- Avoid unrelated refactors.
- Preserve exception, logging, and serialization behavior unless the project has approved a change.
- Document any temporary compatibility shim that must remain during phased rollout.