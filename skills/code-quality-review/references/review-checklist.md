# Code Review Checklist

## Correctness

- Changed conditions, default values, null handling, type narrowing, parsing, serialization, and validation.
- Off-by-one errors, empty collections, missing awaits, stale closures, race conditions, and retry behavior.
- API contracts, schema migrations, backwards compatibility, and versioned behavior.

## Security And Privacy

- Authentication, authorization, tenancy boundaries, secret handling, injection risks, SSRF, unsafe deserialization, and logging of sensitive data.
- Dependency and supply-chain changes, especially new install scripts or privileged runtime permissions.

## Reliability

- Error handling, timeouts, cancellation, idempotency, resource cleanup, observability, and failure modes under partial outages.
- Startup behavior, migrations, cron/job reentrancy, queue processing, and rollback safety.

## Performance

- Unbounded loops, N+1 calls, large allocations, blocking I/O, cache invalidation, query plans, and pagination.

## Tests

- Unit tests for edge cases and boundary conditions.
- Integration tests for contracts, persistence, network calls, and permissions.
- Regression tests for bugs being fixed.
- Negative tests for validation and security-sensitive behavior.
