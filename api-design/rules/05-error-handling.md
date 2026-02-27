# Error Handling

## Procedure

Return a consistent error response structure for all 4xx and 5xx responses:

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "The request body contains invalid fields.",
    "details": [
      {
        "field": "email",
        "reason": "Must be a valid email address.",
        "value": "not-an-email"
      }
    ],
    "requestId": "req_abc123"
  }
}
```

- **`code`**: Machine-readable error identifier (UPPER_SNAKE_CASE).
- **`message`**: Human-readable summary safe to display to end users.
- **`details`**: Optional array with field-level errors for validation failures.
- **`requestId`**: Correlation ID for debugging (also return as `X-Request-Id` header).
- Never expose stack traces, internal paths, or database details in production error responses.

## Rationale

A predictable error format lets clients programmatically handle errors, display meaningful messages to users, and correlate issues with server logs using the request ID.
