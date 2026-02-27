# Request & Response Design

## Procedure

- Use **JSON** (`application/json`) as the default content type.
- Use **camelCase** for JSON property names:
  ```json
  { "userId": 42, "firstName": "Ada", "createdAt": "2025-01-15T09:30:00Z" }
  ```
- Format all timestamps as **ISO 8601** in UTC: `2025-01-15T09:30:00Z`.
- Wrap collection responses in an envelope with metadata:
  ```json
  {
    "data": [ ... ],
    "pagination": { "nextCursor": "abc123", "hasMore": true },
    "meta": { "totalCount": 247 }
  }
  ```
- For single resource responses, return the object directly (no envelope) or under a `"data"` key — pick one convention and be consistent.
- Include a `Content-Type` header in all responses.
- Accept `Content-Type` and validate it — return `415 Unsupported Media Type` for unexpected formats.

## Rationale

Consistent JSON conventions reduce parsing friction for client developers. Envelopes for collections provide a stable place for pagination metadata without conflicting with the resource data. ISO 8601 eliminates timezone ambiguity.
