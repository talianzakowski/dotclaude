# Twisted Integration Checklist

Use this checklist to keep the Klein migration compatible with Twisted deployment.

## Application wiring

- How the current txrestapi resource is mounted into Twisted Web
- How the target Klein application will be mounted
- Whether route prefixes or parent resources must remain stable

## Request lifecycle

- Request body parsing behavior
- Header and cookie handling behavior
- Auth hooks and request context population
- Response writing and finish behavior

## Operational behavior

- Port binding and service startup expectations
- TLS or proxy assumptions
- Logging and metrics hooks
- Error logging behavior

## Test verification

- Route matching parity
- Status code parity
- Response body parity
- Error behavior parity
- Reactor and cleanup safety in tests