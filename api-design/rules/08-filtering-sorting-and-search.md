# Filtering, Sorting & Search

## Procedure

**Filtering** — use query parameters matching field names:
```
GET /users?status=active&role=admin
GET /orders?createdAfter=2025-01-01T00:00:00Z&totalMin=100
```

**Sorting** — use a `sort` parameter with optional `-` prefix for descending:
```
GET /users?sort=createdAt        # ascending (default)
GET /users?sort=-createdAt       # descending
GET /users?sort=-priority,createdAt  # multi-field sort
```

**Search** — use a `q` parameter for full-text search:
```
GET /users?q=ada+lovelace
```

- Document every supported filter and sort field.
- Return `400` for unsupported filter/sort fields rather than silently ignoring them.
- Combine filters with AND logic by default.

## Rationale

Consistent query parameter conventions let clients compose complex queries without learning custom DSLs. Rejecting unknown parameters prevents subtle bugs where a typo silently returns unfiltered data.
