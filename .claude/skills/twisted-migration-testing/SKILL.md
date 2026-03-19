---
name: twisted-migration-testing
description: Testing guidance for Python 2 to 3 and txrestapi to Klein migration in a Twisted service. Use when adding pytest-led regression tests, preserving HTTP contracts, or validating Deferred and reactor behavior safely.
disable-model-invocation: true
---

# Twisted Migration Testing

Design or execute tests for the requested migration seam with pytest as the default direction and Twisted-safe patterns wherever asynchronous lifecycle behavior matters.

## Required context

Read these files before proposing a testing strategy:

- [../../CLAUDE.md](../../CLAUDE.md)
- [../legacy-service-context/runtime-matrix.md](../legacy-service-context/runtime-matrix.md)
- [../legacy-service-context/api-contract.md](../legacy-service-context/api-contract.md) when HTTP behavior is involved
- [test-strategy.md](test-strategy.md)
- [migration-regression-matrix.md](migration-regression-matrix.md)

## Instructions

1. Identify the narrowest seam that proves behavior has not changed.
2. Prefer pytest for new tests unless an existing Twisted utility or reactor-heavy seam makes a Trial-compatible pattern safer.
3. Add tests before code changes when possible.
4. For HTTP migrations, add golden contract tests for routes, methods, auth, status codes, headers, and response bodies.
5. For Deferred-heavy code, use patterns that ensure cleanup and correct async assertions.
6. Ensure timers, sockets, connectors, and other reactor state do not leak across tests.
7. Call out any coverage gap that leaves migration risk unverified.

## Output rules

- Distinguish unit, integration, and HTTP contract coverage.
- State whether pytest alone is sufficient or whether Trial-compatible seams still need dedicated handling.
- Prefer deterministic tests over brittle timing-based checks.