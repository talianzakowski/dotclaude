# Test Strategy

## Default direction

- Prefer pytest for new unit and integration tests.
- Reuse or preserve Trial-compatible patterns when the seam depends directly on reactor lifecycle, Deferred execution, or existing Twisted-specific test helpers.

## Coverage priorities

- Unit tests for pure logic and serialization boundaries.
- Integration tests for module seams and handler wiring.
- Golden HTTP contract tests for endpoint migrations.
- Explicit async behavior tests for Deferred success, failure, and cleanup.

## Twisted safety checks

- Return or await the async result rather than driving the reactor manually.
- Clean up timers and delayed calls.
- Clean up listening ports and outgoing connectors.
- Avoid tests that leave reactor state behind.
- Assert warnings where migration work intentionally emits deprecation or compatibility warnings.

## Project-specific commands to fill in

- Primary pytest command: <fill me>
- Secondary Trial command if still needed: <fill me>
- Single-test invocation examples: <fill me>
- Coverage command: <fill me>