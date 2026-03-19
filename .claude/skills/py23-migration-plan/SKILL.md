---
name: py23-migration-plan
description: Plan a legacy Python 2 to 3 migration for a Twisted service. Use when inventorying Python 2 constructs, sequencing migration work, or designing a test-first porting plan.
disable-model-invocation: true
---

# Python 2 to 3 Migration Plan

Plan the migration for the requested service area.

## Required context

Before planning, read:

- [../../CLAUDE.md](../../CLAUDE.md)
- [../legacy-service-context/runtime-matrix.md](../legacy-service-context/runtime-matrix.md)
- [../legacy-service-context/api-contract.md](../legacy-service-context/api-contract.md) when HTTP behavior is in scope
- [../legacy-service-context/migration-boundaries.md](../legacy-service-context/migration-boundaries.md)
- [checklist.md](checklist.md)
- [output-template.md](output-template.md)

## Instructions

1. Inventory the target modules, packages, or endpoints in scope.
2. Identify Python 2-only syntax, standard library moves, iterator semantics, string and bytes risks, and any metaclass or import edge cases.
3. Identify Twisted-specific risks such as Deferred chains, reactor lifecycle assumptions, protocol usage, or Twisted Web integration.
4. Classify each unit of work by risk, blast radius, and test coverage.
5. Propose a sequencing plan that starts with low-risk, high-confidence work and isolates high-risk endpoints.
6. Define the tests that should exist before code changes begin.
7. Call out missing project facts that block safe planning.

## Output rules

- Use the structure in [output-template.md](output-template.md).
- Be explicit about what should be tested before code changes.
- Separate discovered facts from assumptions.
- If the available project context is incomplete, list the missing details under blockers instead of inventing them.