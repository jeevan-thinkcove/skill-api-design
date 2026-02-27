# Pagination

## Procedure

**Cursor-based pagination** (preferred for most use cases):
```
GET /users?limit=20&cursor=eyJpZCI6MTAwfQ
```
Response:
```json
{
  "data": [ ... ],
  "pagination": {
    "nextCursor": "eyJpZCI6MTIwfQ",
    "previousCursor": "eyJpZCI6ODF9",
    "hasMore": true
  }
}
```

**Offset-based pagination** (when random page access is needed):
```
GET /users?limit=20&offset=40
```
Response:
```json
{
  "data": [ ... ],
  "pagination": {
    "limit": 20,
    "offset": 40,
    "totalCount": 247
  }
}
```

- Default `limit` to a sensible value (e.g., 20). Enforce a maximum (e.g., 100).
- Include `Link` headers for discoverability:
  ```
  Link: <https://api.example.com/v1/users?cursor=abc>; rel="next",
        <https://api.example.com/v1/users?cursor=xyz>; rel="prev"
  ```

## Rationale

Cursor-based pagination is stable under concurrent writes (no skipped or duplicated items) and performs well at scale. Offset pagination is simpler but degrades with large offsets and is vulnerable to data shifting between pages.
