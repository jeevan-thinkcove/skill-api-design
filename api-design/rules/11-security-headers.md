# Security Headers

## Procedure

Include these headers in all API responses:

```
Content-Type: application/json; charset=utf-8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
```

**CORS** (when serving browser clients):
```
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE, OPTIONS
Access-Control-Allow-Headers: Authorization, Content-Type, X-Request-Id
Access-Control-Max-Age: 86400
```

- Never use `Access-Control-Allow-Origin: *` with credentialed requests.
- Always require HTTPS in production — redirect HTTP to HTTPS.
- Set `Content-Security-Policy: default-src 'none'` for API-only services.

## Rationale

Security headers protect against common web vulnerabilities (XSS, clickjacking, MIME sniffing, man-in-the-middle). HSTS ensures browsers always use HTTPS after the first visit. Restrictive CORS prevents unauthorized cross-origin access.
