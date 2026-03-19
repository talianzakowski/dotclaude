# Module Migration Checklist

## Syntax and language updates

- Convert old exception syntax.
- Replace Python 2-only builtins and type names.
- Fix imports moved in Python 3.
- Update metaclass declarations where needed.
- Remove implicit relative imports.

## Semantic checks

- Validate text versus bytes boundaries.
- Validate integer division behavior.
- Check iterator consumption and dict view behavior.
- Check sorting or ordering assumptions.

## Twisted checks

- Verify Deferred callbacks and errbacks still behave correctly.
- Verify exceptions still propagate through Twisted seams as expected.
- Verify any request or protocol object interactions remain compatible.

## Test checks

- Add or update unit tests first.
- Add or update integration tests where module boundaries are important.
- Add HTTP contract tests if public behavior can change indirectly.