---
name: txrestapi-to-klein
description: Migrate a txrestapi endpoint or resource tree to Klein while preserving external API behavior and Twisted runtime compatibility. Use when converting routes, request handlers, or Twisted web integration from txrestapi to Klein.
disable-model-invocation: true
---

# txrestapi to Klein Migration

Convert the requested txrestapi endpoint, resource tree, or handler set to Klein without changing the public HTTP contract.

## Required context

Before proposing or making changes, read:

- [../../CLAUDE.md](../../CLAUDE.md)
- [../legacy-service-context/runtime-matrix.md](../legacy-service-context/runtime-matrix.md)
- [../legacy-service-context/api-contract.md](../legacy-service-context/api-contract.md)
- [../legacy-service-context/migration-boundaries.md](../legacy-service-context/migration-boundaries.md)
- [route-mapping-template.md](route-mapping-template.md)
- [request-response-contract-template.md](request-response-contract-template.md)
- [twisted-integration-checklist.md](twisted-integration-checklist.md)

## Workflow

1. Identify the exact txrestapi routes, resources, and helper layers in scope.
2. Capture the current request and response contract before changing handler code.
3. Add tests that lock in current path matching, methods, auth behavior, status codes, headers, and response bodies.
4. Map the old resource structure to Klein routes and route parameters.
5. Preserve Twisted deployment assumptions, request lifecycle behavior, and integration points.
6. Migrate one endpoint or tightly related group at a time.
7. Compare old and new behavior directly through tests and representative requests.
8. Stop if required project facts such as auth, mounting, or serialization rules are missing.

## Non-negotiables

- Preserve external API behavior exactly unless the project explicitly approves a change.
- Preserve error body shape and status code semantics.
- Preserve auth and permission behavior.
- Preserve operational compatibility with the existing Twisted runtime and deployment model.