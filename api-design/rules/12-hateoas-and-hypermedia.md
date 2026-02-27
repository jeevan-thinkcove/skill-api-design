# HATEOAS & Hypermedia

## Procedure

Include `_links` in responses to make APIs self-describing:

```json
{
  "id": 42,
  "name": "Ada Lovelace",
  "email": "ada@example.com",
  "_links": {
    "self": { "href": "/v1/users/42" },
    "orders": { "href": "/v1/users/42/orders" },
    "update": { "href": "/v1/users/42", "method": "PATCH" },
    "delete": { "href": "/v1/users/42", "method": "DELETE" }
  }
}
```

- Use standard link relations where applicable: `self`, `next`, `prev`, `first`, `last`.
- Only include links for actions the current user is authorized to perform.
- For collection responses, include navigation links in the top-level `_links`.

## Rationale

Hypermedia links decouple clients from hardcoded URL construction, making APIs evolvable. Clients discover available actions from the response itself, reducing out-of-band documentation dependency and enabling dynamic UIs that adapt to server-side permissions.
