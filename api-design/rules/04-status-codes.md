# Status Codes

## Procedure

**Success (2xx):**
| Code | When to Use |
|------|------------|
| `200 OK` | Successful GET, PUT, PATCH, or DELETE |
| `201 Created` | Successful POST that creates a resource (include `Location` header) |
| `202 Accepted` | Request accepted for async processing |
| `204 No Content` | Successful DELETE or PUT with no response body |

**Redirection (3xx):**
| Code | When to Use |
|------|------------|
| `301 Moved Permanently` | Resource URL has changed permanently |
| `304 Not Modified` | Conditional GET — client cache is still valid |

**Client Error (4xx):**
| Code | When to Use |
|------|------------|
| `400 Bad Request` | Malformed syntax or invalid request body |
| `401 Unauthorized` | Missing or invalid authentication |
| `403 Forbidden` | Authenticated but lacks permission |
| `404 Not Found` | Resource does not exist |
| `409 Conflict` | State conflict (e.g., duplicate creation, version mismatch) |
| `422 Unprocessable Entity` | Valid syntax but semantic errors (e.g., validation failures) |
| `429 Too Many Requests` | Rate limit exceeded |

**Server Error (5xx):**
| Code | When to Use |
|------|------------|
| `500 Internal Server Error` | Unexpected server failure |
| `502 Bad Gateway` | Upstream service failure |
| `503 Service Unavailable` | Temporary overload or maintenance (include `Retry-After`) |

- Never return `200` with an error message in the body.
- Use `404` for missing resources, not `200` with `null`.

## Rationale

HTTP status codes are machine-readable signals that clients and infrastructure (load balancers, monitoring, retries) depend on. Using them correctly enables automated error handling and accurate observability.
