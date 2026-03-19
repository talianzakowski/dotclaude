# Runtime Matrix

Fill in this file with the concrete environment data for the service.

## Versions

- Current production Python: <fill me>
- Target Python: <fill me>
- Current Twisted: <fill me>
- Allowed Twisted range during migration: <fill me>
- Current txrestapi: <fill me>
- Target Klein: <fill me>
- Other pinned dependencies that constrain migration: <fill me>

## Tooling

- Package manager: <fill me>
- Install command: <fill me>
- Primary test command: <fill me>
- Secondary Twisted or Trial command: <fill me>
- Lint command: <fill me>
- Format command: <fill me>

## Runtime and deployment

- Service entrypoint: <fill me>
- How the Twisted application is started: <fill me>
- Reactor assumptions: <fill me>
- Port binding strategy: <fill me>
- Auth/session middleware dependencies: <fill me>
- Logging and metrics dependencies: <fill me>

## CI and release

- CI environment: <fill me>
- Supported operating system or container base: <fill me>
- Deployment pipeline: <fill me>
- Rollback mechanism: <fill me>

## Notes

- Record any dependency that blocks Python 3 or Klein adoption.
- Record any operational rule that the migration must preserve.