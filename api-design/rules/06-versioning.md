# Versioning

## Procedure

- Use **URL path versioning** as the default strategy: `/v1/users`, `/v2/users`.
- Increment the major version only for breaking changes.
- When deprecating a version:
  1. Add a `Deprecation` header: `Deprecation: true`.
  2. Add a `Sunset` header with the removal date: `Sunset: Sat, 01 Mar 2026 00:00:00 GMT`.
  3. Document the migration path.
  4. Maintain the deprecated version for at least 6 months.
- Alternative: use the `Accept` header for versioning (`Accept: application/vnd.example.v2+json`) when URL versioning is not practical.

## Rationale

URL path versioning is the most visible and debuggable approach — version is apparent in every request. Clear deprecation timelines give clients time to migrate without surprises.
