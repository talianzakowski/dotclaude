---
name: migration-review
description: Review a Python 2 to 3 or txrestapi to Klein migration for regressions. Use when checking for API drift, leftover Python 2 idioms, Twisted lifecycle hazards, and missing migration tests before merge.
disable-model-invocation: true
---

# Migration Review

Review the requested migration diff or work area with a regression-first mindset.

## Required context

Read these before reviewing:

- [../../CLAUDE.md](../../CLAUDE.md)
- [../legacy-service-context/api-contract.md](../legacy-service-context/api-contract.md) when public HTTP behavior is involved
- [../legacy-service-context/migration-boundaries.md](../legacy-service-context/migration-boundaries.md)
- [../twisted-migration-testing/migration-regression-matrix.md](../twisted-migration-testing/migration-regression-matrix.md)

## Review priorities

1. Accidental API contract drift.
2. Remaining Python 2-only syntax or semantics.
3. Text versus bytes regressions.
4. Twisted reactor, Deferred, or request lifecycle hazards.
5. Missing negative-path, auth, or error-contract tests.
6. Undocumented assumptions that should be promoted into the context files.

## Output rules

- List findings first, ordered by severity.
- Reference the compatibility rule that each finding violates.
- If there are no findings, state residual risks or testing gaps explicitly.