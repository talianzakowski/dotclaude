---
name: legacy-service-context
description: Background knowledge for a legacy Twisted Python service migration. Use when working on Python 2 to 3 migration, txrestapi to Klein conversion, Twisted compatibility, or regression-sensitive API changes.
user-invocable: false
---

# Legacy Service Context

Load this skill when work touches Python 2 to 3 migration, Twisted HTTP behavior, Klein adoption, or compatibility-sensitive testing.

## Reference files

- Read [runtime-matrix.md](runtime-matrix.md) for version constraints, tooling, runtime, deployment, and CI facts.
- Read [api-contract.md](api-contract.md) for endpoint contracts, payload expectations, auth rules, and client-sensitive behavior.
- Read [migration-boundaries.md](migration-boundaries.md) for explicit rules about what may change and what must remain stable.

## Usage guidance

- Treat these documents as the first source of truth for project-specific facts.
- If a required fact is missing, stop and ask for that fact instead of guessing.
- Prefer updating the relevant reference document when the project clarifies a migration rule or compatibility constraint.