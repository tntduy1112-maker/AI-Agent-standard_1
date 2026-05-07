# Security Checklist

> Quick reference for security review. See `.claude/rules/security.md` for full rules.

## Pre-Commit Checks

- [ ] No secrets in code (API keys, passwords, tokens)
- [ ] `.gitignore` excludes sensitive files (`.env`, credentials)
- [ ] `.env.example` contains only placeholder values
- [ ] No hardcoded URLs with credentials
- [ ] `go mod verify` passes (Go)

## Authentication (Go-Specific)

- [ ] Passwords hashed with bcrypt (rounds >= 12)
- [ ] JWT RS256 (asymmetric) with per-device RSA key pairs
- [ ] Access token: 15min expiry
- [ ] Refresh token: 7 day expiry, HttpOnly cookie
- [ ] Rate limiting on auth endpoints (5 req/s, burst 10)
- [ ] Password history prevents reuse of last 10 passwords
- [ ] Spam detection with Cuckoo filter
- [ ] IP blacklist middleware enabled
- [ ] Logout invalidates device public key

## Authorization

- [ ] Every endpoint has `AuthorizationMiddleware()`
- [ ] Resource ownership verified (userId matches device.UserID)
- [ ] Device ID validated against database
- [ ] JWT claims verified (userInfo, exp)
- [ ] Admin functions protected

## Input Validation (Go)

- [ ] All inputs validated with struct binding tags
- [ ] `binding:"required,email,max=255"` for emails
- [ ] `binding:"required,min=6,max=128"` for passwords
- [ ] SQL queries via sqlc (parameterized)
- [ ] HTML sanitized with bluemonday
- [ ] Request size limited (1MB max)

## Security Headers (Go/Gin)

```go
// Required headers in SecurityHeadersMiddleware
c.Header("X-Content-Type-Options", "nosniff")
c.Header("X-Frame-Options", "DENY")
c.Header("X-XSS-Protection", "1; mode=block")
c.Header("Strict-Transport-Security", "max-age=31536000")
c.Header("Content-Security-Policy", "default-src 'self'")
```

## Middleware Stack (12 layers)

- [ ] 1. IP Blacklist
- [ ] 2. CORS
- [ ] 3. Security Headers (Helmet)
- [ ] 4. Custom Headers
- [ ] 5. CSRF Protection
- [ ] 6. Request Size Limiter
- [ ] 7. Rate Limiter
- [ ] 8. Request Logging
- [ ] 9. Path Traversal Prevention
- [ ] 10. Content-Type Validation
- [ ] 11. Parameter Sanitization
- [ ] 12. Authorization

## CORS

- [ ] Restrictive origin allowlist (no `*` in production)
- [ ] Credentials mode: `true`
- [ ] Methods restricted to needed verbs

## Data Protection

- [ ] Hidden email/phone in responses (`helpers.HideEmail()`)
- [ ] No secrets in logs (Pino structured logging)
- [ ] PII encrypted when required
- [ ] HTTPS enforced
- [ ] Database connections use SSL

## Dependencies (Go)

```bash
# Run regularly
go list -m all
govulncheck ./...
go mod verify
```

- [ ] No critical vulnerabilities (`govulncheck` clean)
- [ ] `go.sum` committed (checksum verification)
- [ ] Dependencies up to date

## Error Handling

- [ ] Custom error codes (not raw messages)
- [ ] No stack traces exposed
- [ ] No database details in errors
- [ ] No internal paths revealed

## OWASP Top 10 Quick Check

| # | Vulnerability | Go Check |
|---|--------------|----------|
| 1 | Broken Access Control | `AuthorizationMiddleware()` on all routes? |
| 2 | Cryptographic Failures | RS256 JWT? bcrypt? HTTPS? |
| 3 | Injection | sqlc parameterized? bluemonday sanitize? |
| 4 | Insecure Design | Threat modeling done? |
| 5 | Security Misconfiguration | All 12 middlewares enabled? |
| 6 | Vulnerable Components | `govulncheck` clean? |
| 7 | Auth Failures | Rate limit? Password history? Cuckoo filter? |
| 8 | Data Integrity | JWT signatures verified with RSA public key? |
| 9 | Logging Failures | Security events logged? Telegram alerts? |
| 10 | SSRF | External URLs validated? |
