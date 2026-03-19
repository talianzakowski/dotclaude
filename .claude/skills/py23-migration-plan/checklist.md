# Planning Checklist

Use this checklist when building a migration plan.

## Python 2 constructs to look for

- `print` statements
- old exception syntax
- `unicode`, `basestring`, `long`
- `xrange`, `iteritems`, `itervalues`, `iterkeys`
- implicit relative imports
- old metaclass declarations
- `StringIO` and `cStringIO`
- standard library moves such as `urlparse`, `ConfigParser`, or `Queue`

## Python 3 compatibility risks

- text versus bytes boundaries
- integer division changes
- iterator exhaustion and lazy views
- dict ordering assumptions
- exception message formatting or serialization differences

## Twisted-specific risks

- Deferred callback chains and error propagation
- reactor cleanup assumptions
- unclosed listening ports or connectors in tests
- `callLater` timers that outlive a test
- Twisted Web request or response handling behavior
- old resource trees or txrestapi abstractions that hide route behavior

## Planning outputs

- migration phases
- module or endpoint risk classification
- minimum test additions before code changes
- blockers requiring project-specific clarification