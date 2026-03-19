# Legacy Python Migration Context

This repository contains Claude skills for migrating one legacy Twisted-based Python service from Python 2 to Python 3 while preserving externally visible behavior.

## Primary objective

- Migrate Python 2 code to Python 3 incrementally.
- Preserve public API behavior unless a later decision explicitly approves a contract change.
- Convert txrestapi-based HTTP resources to Klein while retaining compatibility with the Twisted runtime and deployment model.
- Prefer test-first changes and regression-oriented verification.

## Working assumptions

- Testing direction is pytest-first.
- Twisted-specific seams may still require Trial-compatible patterns where reactor or Deferred behavior is central.
- Migration should proceed module by module or endpoint by endpoint, not as a single large rewrite.

## Project-specific information to fill in

Replace every placeholder in this file before relying on the skills for real migration work.

- Service name: <fill me>
- Business purpose of the service: <fill me>
- Current production Python version: <fill me>
- Target Python version: <fill me>
- Current Twisted version: <fill me>
- Target Twisted version or allowed range: <fill me>
- Current Klein version or target Klein version: <fill me>
- Package manager and install command: <fill me>
- Unit and integration test commands: <fill me>
- Lint and formatting commands: <fill me>
- Deployment model: <fill me>
- Runtime environment details: <fill me>
- Authentication and authorization model: <fill me>
- Rollback strategy: <fill me>

## Compatibility rules

- Preserve endpoint paths, HTTP methods, status codes, response body shapes, and error bodies unless a change is explicitly approved.
- Preserve authentication and authorization behavior.
- Preserve Twisted integration points that production deployment depends on.
- Do not remove compatibility behavior until tests and rollout planning show it is safe.

## Migration boundaries

- Avoid broad opportunistic refactors during syntax migration.
- Prefer narrow, reviewable diffs.
- Treat string and bytes behavior as a first-class migration risk.
- Treat Twisted reactor lifecycle handling as a first-class regression risk.

## Required evidence before declaring work complete

- Relevant tests added or updated first.
- Old and new behavior compared at the module or endpoint seam.
- Any API or runtime assumption documented in a supporting skill file.
- Remaining risks and follow-up items called out explicitly.