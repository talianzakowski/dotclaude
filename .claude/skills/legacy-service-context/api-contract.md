# API Contract

Capture the externally visible behavior that must remain stable.

## Service-wide rules

- Base path or host conventions: <fill me>
- Authentication model: <fill me>
- Authorization model: <fill me>
- Standard error envelope: <fill me>
- Serialization format and charset rules: <fill me>
- Backward-compatibility promises to clients: <fill me>

## Endpoint inventory template

Repeat this block for every endpoint or route family.

### Endpoint

- Name: <fill me>
- Path: <fill me>
- Method: <fill me>
- Existing txrestapi handler or resource: <fill me>
- Input schema or expected parameters: <fill me>
- Success status code and response body shape: <fill me>
- Error status codes and response body shape: <fill me>
- Auth and permission rules: <fill me>
- Idempotency or retry behavior: <fill me>
- Streaming, chunked, or long-poll behavior: <fill me>
- Client quirks or undocumented dependencies: <fill me>
- Representative request example: <fill me>
- Representative response example: <fill me>

## Notes

- Include examples taken from production-safe fixtures or sanitized captures where possible.
- Record undocumented behavior that clients rely on, even if it should not exist.