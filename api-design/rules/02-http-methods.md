# HTTP Methods

## Procedure

| Method | Purpose | Idempotent | Safe | Request Body |
|--------|---------|-----------|------|-------------|
| `GET` | Retrieve a resource or collection | Yes | Yes | No |
| `POST` | Create a new resource | No | No | Yes |
| `PUT` | Replace an entire resource | Yes | No | Yes |
| `PATCH` | Partially update a resource | No* | No | Yes |
| `DELETE` | Remove a resource | Yes | No | Optional |

*PATCH can be made idempotent with proper design but is not required to be.

- Use `POST` for actions that don't map to CRUD — nest under the resource: `POST /orders/{id}/cancel`.
- Return `405 Method Not Allowed` for unsupported methods on a valid resource.
- Always support `HEAD` and `OPTIONS` on every endpoint.

## Rationale

Correct method semantics enable caching (GET), safe retries (PUT, DELETE), and predictable behavior for intermediaries like proxies and CDNs. Misusing methods (e.g., GET with side effects) breaks these guarantees.
