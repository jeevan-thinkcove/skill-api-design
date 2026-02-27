# Rate Limiting

## Procedure

- Include rate limit headers in every response:
  ```
  X-RateLimit-Limit: 1000
  X-RateLimit-Remaining: 994
  X-RateLimit-Reset: 1706140800
  ```
- When the limit is exceeded, return `429 Too Many Requests` with:
  ```
  Retry-After: 30
  ```
  ```json
  {
    "error": {
      "code": "RATE_LIMIT_EXCEEDED",
      "message": "Too many requests. Please retry after 30 seconds.",
      "retryAfter": 30
    }
  }
  ```
- Apply rate limits per API key or per authenticated user, not per IP alone.
- Use tiered rate limits: higher limits for authenticated users, lower for anonymous.
- Consider separate limits for different endpoint categories (reads vs. writes).

## Rationale

Rate limit headers let well-behaved clients self-throttle before hitting limits. The `Retry-After` header enables automatic backoff. Per-key limits prevent one client from impacting others.
