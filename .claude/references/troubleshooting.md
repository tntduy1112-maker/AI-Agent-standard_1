# Troubleshooting Guide

> Common development issues and their solutions. Add new issues as they are encountered.

---

## CORS Issues

### Problem: CORS preflight fails with credentials

**Error message**:
```
Access to XMLHttpRequest has been blocked by CORS policy: Response to preflight request doesn't pass access control check: The value of the 'Access-Control-Allow-Origin' header in the response must not be the wildcard '*' when the request's credentials mode is 'include'.
```

**Root cause**: When `withCredentials: true` is set in axios (or `credentials: 'include'` in fetch), the server cannot respond with `Access-Control-Allow-Origin: *`. The CORS spec requires an explicit origin.

**Solution** (Go/Gin):
```go
func CORS() gin.HandlerFunc {
    return func(c *gin.Context) {
        // Use the actual request origin, not wildcard
        origin := c.Request.Header.Get("Origin")
        if origin == "" {
            origin = "http://localhost:5173" // fallback
        }
        c.Header("Access-Control-Allow-Origin", origin)
        c.Header("Access-Control-Allow-Credentials", "true")
        // ... other headers
    }
}
```

**Prevention**: Always use explicit origins when `Allow-Credentials: true` is needed.

---

## Port Conflicts

### Problem: Backend port already in use

**Symptoms**: Server fails to start or connects to wrong service.

**Diagnosis**:
```bash
# Find what's using a port
lsof -i :8080

# List all Docker containers with ports
docker ps --format "table {{.Names}}\t{{.Ports}}"
```

**Solution**: Use different ports for different projects:

| Project | API Port | DB Port | Redis Port |
|---------|----------|---------|------------|
| Trello Agent | 8080 | 5432 | 6379 |
| Merchant Admin | 8081 | 5433 | 6380 |

**Files to update**:
- `Backend/internal/config/config.go` - default ports
- `Backend/docker-compose.dev.yml` - exposed ports
- `Frontend/src/lib/api.ts` - API base URL

---

## Docker/Database Issues

### Problem: Database not created or has stale data

**Symptoms**: `FATAL: database "xxx" does not exist` or wrong tables.

**Root cause**: Docker volumes persist data. Changing `POSTGRES_DB` in docker-compose doesn't recreate the database if the volume already exists.

**Solution**:
```bash
# Remove containers AND volumes, then recreate
docker compose -f docker-compose.dev.yml down -v
docker compose -f docker-compose.dev.yml up -d
```

**Prevention**: Use unique volume names per project or explicitly manage database lifecycle.

---

## Frontend Build Issues

### Problem: Tailwind v4 PostCSS plugin error

**Error**: `It looks like you're trying to use tailwindcss directly as a PostCSS plugin`

**Solution**: Install the PostCSS plugin wrapper:
```bash
npm install @tailwindcss/postcss
```

Update `postcss.config.js`:
```js
export default {
  plugins: {
    '@tailwindcss/postcss': {},
  },
};
```

### Problem: Unknown utility classes (border-border, bg-background)

**Error**: `Cannot apply unknown utility class`

**Root cause**: Tailwind v4 uses `@theme` block instead of CSS variables in `:root`.

**Solution**: Use Tailwind v4 syntax in `index.css`:
```css
@import "tailwindcss";

@theme {
  --color-background: oklch(1 0 0);
  --color-foreground: oklch(0.145 0 0);
  --color-border: oklch(0.922 0 0);
  /* ... */
}
```

---

## TypeScript Issues

### Problem: Cannot find namespace 'NodeJS'

**Error**: `Cannot find namespace 'NodeJS'.ts(2503)`

**Solution**: Replace `NodeJS.Timeout` with:
```typescript
ReturnType<typeof setTimeout>
```

This is more portable and doesn't require Node.js types in browser code.

---

## Quick Diagnostic Commands

```bash
# Check if servers are running
lsof -i :5173  # Frontend
lsof -i :8081  # Backend

# Check Docker containers
docker ps --filter "name=merchant_admin"

# Test backend health
curl http://localhost:8081/health

# Test CORS preflight
curl -I -X OPTIONS http://localhost:8081/api/v1/auth/login \
  -H "Origin: http://localhost:5173" \
  -H "Access-Control-Request-Method: POST"

# Check database tables
docker exec merchant_admin_postgres psql -U postgres -d merchant_admin -c "\dt"

# View backend logs
tail -f /tmp/backend.log
```
