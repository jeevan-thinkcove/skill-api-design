# URL & Resource Naming

## Procedure

- Use **nouns** for resource names, never verbs: `/users`, `/orders`, `/invoices`.
- Use **plural** forms for collection endpoints: `/users` not `/user`.
- Use **kebab-case** for multi-word resource names: `/order-items`, `/user-profiles`.
- Nest resources to express relationships, but limit to one level of depth:
  ```
  GET /users/{userId}/orders          ✅ clear relationship
  GET /users/{userId}/orders/{orderId}/items  ⚠️  consider promoting to /order-items?orderId={id}
  ```
- Use path parameters for identity (`/users/{id}`) and query parameters for filtering (`/users?role=admin`).
- Keep base URLs short and predictable: `https://api.example.com/v1/`.

## Rationale

Noun-based, plural URLs create a uniform interface that clients can predict without reading documentation. Limiting nesting depth prevents brittle, deeply coupled URL structures that break when relationships change.
