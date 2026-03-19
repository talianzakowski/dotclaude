# Migration Boundaries

Document the scope guardrails for the migration.

## Must remain compatible

- HTTP routes, methods, and status codes unless explicitly approved otherwise.
- Response body structure and error body structure unless explicitly approved otherwise.
- Authentication and authorization decisions.
- Deployment and Twisted runtime integration that production depends on.

## May change with approval

- Internal module layout.
- Helper abstractions used by request handlers.
- Test harness organization.
- Dependency versions within an agreed compatibility window.

## Explicit non-goals

- Large-scale framework rewrites beyond txrestapi to Klein.
- Business logic redesign.
- API cleanup that changes client-visible behavior without a separate decision.
- Opportunistic style-only churn across unrelated modules.

## Open decisions to fill in

- Are there legacy endpoints that can be deprecated during the migration: <fill me>
- Are there Python 2 compatibility shims that must remain temporarily: <fill me>
- Are there release windows or freeze periods that affect sequencing: <fill me>