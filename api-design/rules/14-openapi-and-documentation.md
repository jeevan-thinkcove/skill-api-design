# OpenAPI & Documentation

## Procedure

- Adopt a **spec-first design** approach: write the OpenAPI specification before implementing endpoints.
- Use **OpenAPI 3.1** (or latest stable version) as the specification format.
- Include in every operation:
  - Summary and description.
  - Request body schema with examples.
  - All possible response codes with schemas.
  - Authentication requirements (`security` field).
- Serve the spec at a well-known path: `GET /openapi.json` or `GET /openapi.yaml`.
- Generate interactive documentation (Swagger UI, Redoc) from the spec.
- Validate requests and responses against the spec in tests.
- Example operation:
  ```yaml
  /users:
    post:
      operationId: createUser
      summary: Create a new user
      tags: [Users]
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateUserRequest'
            example:
              email: "ada@example.com"
              name: "Ada Lovelace"
      responses:
        '201':
          description: User created
          headers:
            Location:
              schema:
                type: string
              example: /v1/users/42
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '400':
          $ref: '#/components/responses/BadRequest'
        '409':
          $ref: '#/components/responses/Conflict'
  ```

## Rationale

Spec-first design ensures the API contract is agreed upon before implementation begins, preventing drift between documentation and behavior. OpenAPI enables automated code generation, testing, and client SDK creation, dramatically reducing integration effort.
