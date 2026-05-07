# Security Rules

## 🚨 CRITICAL — Never Violate These

- **Never** hardcode secrets, API keys, passwords, or tokens in source code
- **Never** commit `.env` files to version control
- **Never** log sensitive data (passwords, tokens, PII)
- **Never** use string interpolation in SQL queries
- **Always** validate and sanitize all user inputs

## Environment Variables (Go + Viper)
```go
// ✅ Always use Viper for configuration
import "github.com/spf13/viper"

dbPassword := viper.GetString("database.password")
jwtSecret := viper.GetString("jwt.secret")

// ❌ Never hardcode secrets
const dbPassword = "mypassword123"
```

## Input Validation (Go)
```go
// ✅ Validate all incoming data with struct binding tags
type BodyLoginRequest struct {
    Email    string `json:"email" binding:"required,email,max=255"`
    Password string `json:"password" binding:"required,min=8,max=128"`
}

// Validate in controller
if err := c.ShouldBindJSON(&reqBody); err != nil {
    response.BadRequestError(c, response.ErrCodeValidation)
    return
}

// ✅ Sanitize HTML to prevent XSS
import "github.com/microcosm-cc/bluemonday"
p := bluemonday.UGCPolicy()
cleanContent := p.Sanitize(userInput)
```

## Authentication (JWT RS256)
- Use **JWT RS256** (asymmetric) with per-device key pairs
- Access token: 15 min expiry
- Refresh token: 7 day expiry, HttpOnly cookie
- Hash passwords with **bcrypt** (rounds: 12+)
- Implement password history (prevent last 10 reuse)

```go
import "golang.org/x/crypto/bcrypt"

// Hash password
hashed, _ := bcrypt.GenerateFromPassword([]byte(password), 12)

// Compare password
err := bcrypt.CompareHashAndPassword([]byte(hashed), []byte(password))

// JWT RS256 with RSA key pairs
import "github.com/golang-jwt/jwt"

token := jwt.NewWithClaims(jwt.SigningMethodRS256, jwt.MapClaims{
    "userInfo": payload,
    "exp":      time.Now().Add(15 * time.Minute).Unix(),
})
tokenString, _ := token.SignedString(privateKey)
```

## Authorization (Go)
```go
// ✅ Check permissions on every protected route
v1.Use(middlewares.AuthorizationMiddleware())
v1.GET("/profile/:id", utils.AsyncHandler(controller.GetProfileUser))

// ✅ Verify resource ownership
if userId != resultDevice.UserID {
    response.UnauthorizedError(c, response.ErrUserNotExit)
    return
}
```

## HTTP Security Headers (Gin)
```go
// Security headers middleware
func SecurityHeadersMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Header("X-Content-Type-Options", "nosniff")
        c.Header("X-Frame-Options", "DENY")
        c.Header("X-XSS-Protection", "1; mode=block")
        c.Header("Strict-Transport-Security", "max-age=31536000; includeSubDomains")
        c.Header("Content-Security-Policy", "default-src 'self'")
        c.Next()
    }
}

// CORS middleware
func CORSMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Header("Access-Control-Allow-Origin", os.Getenv("ALLOWED_ORIGINS"))
        c.Header("Access-Control-Allow-Credentials", "true")
        c.Header("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
        c.Next()
    }
}
```

## Rate Limiting (Go)
```go
import "golang.org/x/time/rate"

func RateLimiter(rps float64, burst int) gin.HandlerFunc {
    limiter := rate.NewLimiter(rate.Limit(rps), burst)
    return func(c *gin.Context) {
        if !limiter.Allow() {
            response.TooManyRequestsError(c, response.ErrCodeTooManyRequests)
            return
        }
        c.Next()
    }
}

// Apply: 5 requests per second, burst of 10
r.Use(middlewares.RateLimiter(5, 10))
```

## SQL Injection Prevention
- Always use sqlc generated queries (parameterized)
- Never concatenate user input into SQL strings

```go
// ✅ sqlc generated (safe)
user, _ := repo.GetUserByEmail(db, email)

// ❌ Never do this
query := fmt.Sprintf("SELECT * FROM users WHERE email = '%s'", email)
```

## Dependency Security
```bash
# Audit Go dependencies
go list -m all
govulncheck ./...

# Verify module checksums
go mod verify
```

## Additional Security Layers (from Go_Secure_Auth_Pro)
- IP Blacklist middleware
- Cuckoo filter for non-existent user detection
- Spam detection with Redis (block after N attempts)
- Path traversal prevention
- Request size limiter
- Content-Type validation
- Parameter sanitization
