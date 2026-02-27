# Idempotency

## Procedure

- Accept an `Idempotency-Key` header for non-idempotent operations (POST):
  ```
  Idempotency-Key: 7c4a8d09ca3762af
  ```
- Server behavior:
  1. On first request: process normally, store the response keyed by the idempotency key.
  2. On duplicate request (same key): return the stored response without re-processing.
  3. Key expiration: retain stored responses for at least 24 hours.
- Return `409 Conflict` if the same key is used with a different request body.
- Return `422 Unprocessable Entity` if the key format is invalid.
- `GET`, `PUT`, and `DELETE` are inherently idempotent — the header is only needed for `POST` and non-idempotent `PATCH` operations.

## Rationale

Network failures and client retries are inevitable. The idempotency key pattern prevents duplicate side effects (double charges, duplicate records) while letting clients safely retry without risk. This is critical for payment and financial APIs.
