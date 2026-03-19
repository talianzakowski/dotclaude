# .claude Skill Pack

This directory contains a project-local Claude skill pack for migrating one legacy Twisted service from Python 2 to Python 3 and converting txrestapi endpoints to Klein without changing the public API contract.

## Suggested invocation order

1. Fill the project-specific placeholders in [CLAUDE.md](CLAUDE.md).
2. Fill the reference documents under [skills/legacy-service-context](skills/legacy-service-context).
3. Use `/py23-migration-plan <scope>` to plan the migration slice.
4. Use `/twisted-migration-testing <scope>` to define or refine the required tests.
5. Use `/py23-module-migration <module>` for focused Python 3 porting work.
6. Use `/txrestapi-to-klein <endpoint or route family>` for HTTP migration work.
7. Use `/migration-review <scope>` before merge.

## Files you should fill in first

- [CLAUDE.md](CLAUDE.md)
- [skills/legacy-service-context/runtime-matrix.md](skills/legacy-service-context/runtime-matrix.md)
- [skills/legacy-service-context/api-contract.md](skills/legacy-service-context/api-contract.md)
- [skills/legacy-service-context/migration-boundaries.md](skills/legacy-service-context/migration-boundaries.md)
- [skills/twisted-migration-testing/migration-regression-matrix.md](skills/twisted-migration-testing/migration-regression-matrix.md)

## What each skill does

- `legacy-service-context`: hidden background knowledge for service facts and migration rules.
- `py23-migration-plan`: explicit planning workflow for sequencing migration work.
- `py23-module-migration`: focused module-level Python 3 migration workflow.
- `txrestapi-to-klein`: explicit endpoint migration workflow with strict API compatibility requirements.
- `twisted-migration-testing`: pytest-first but Twisted-aware testing guidance.
- `migration-review`: review workflow for catching regressions and missing tests.

## Notes

- The skills are intentionally manual for risky migration work.
- Supporting reference files hold project facts so the `SKILL.md` files stay short and stable.