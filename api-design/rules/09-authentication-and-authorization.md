# Authentication & Authorization

## Procedure

- Use **Bearer tokens** in the `Authorization` header as the primary auth mechanism:
  ```
  Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
  ```
- Support **API keys** for server-to-server communication, passed in a custom header:
  ```
  X-API-Key: sk_live_abc123
  ```
- For user-facing applications, implement **OAuth 2.0** with PKCE for authorization code flow.
- Return `401 Unauthorized` when credentials are missing or invalid.
- Return `403 Forbidden` when credentials are valid but permissions are insufficient.
- Include a `WWW-Authenticate` header in `401` responses:
  ```
  WWW-Authenticate: Bearer realm="api", error="invalid_token"
  ```
- Never pass credentials in URL query parameters (they appear in logs and browser history).

## Rationale

The `Authorization` header is the standard mechanism supported by all HTTP clients and infrastructure. OAuth 2.0 with PKCE is the current industry standard for delegated authorization. Separating authentication (401) from authorization (403) helps clients take the correct remedial action.
