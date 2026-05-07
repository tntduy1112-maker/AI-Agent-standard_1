# Technology Stack — Selection & Standards

> This rule defines the **approved tech stack** for all projects. When starting a new project or proposing a new dependency, follow the decision criteria below.

---

## 🗂️ Quick Reference — Approved Stack

### Frontend

| Layer | Primary Choice | Alternative | Avoid |
|-------|---------------|-------------|-------|
| **Frontend — Landing/SEO** | Next.js 14+ (App Router) | — | CRA (deprecated) |
| **Frontend — Admin/Dashboard** | React + Vite (SPA) | — | Next.js (overkill for admin) |
| **UI Components** | shadcn/ui + Radix UI | Chakra UI | MUI (too heavy) |
| **Styling** | Tailwind CSS | CSS Modules | Styled-components (runtime cost) |
| **State Management** | Zustand | Redux Toolkit | MobX, Recoil |
| **Data Fetching** | TanStack Query (React Query) | SWR | Axios alone |
| **E2E Testing** | Playwright | Cypress | Selenium |

### Backend (Go)

| Layer | Primary Choice | Alternative | Avoid |
|-------|---------------|-------------|-------|
| **Language** | Go 1.22+ | — | Node.js for new services |
| **Framework** | Gin | Echo, Fiber | net/http alone |
| **API Style** | REST (default) | gRPC (internal) | GraphQL (unless needed) |
| **Database** | PostgreSQL | — | MySQL (prefer PG) |
| **DB Driver** | lib/pq | pgx | — |
| **SQL Generator** | sqlc | — | GORM, raw SQL |
| **Cache** | Redis (go-redis/v9) | — | Memcached |
| **Queue — Simple** | BullMQ via Redis | — | — |
| **Queue — Enterprise** | RabbitMQ (amqp091-go) | Kafka (kafkajs) | — |
| **Auth** | JWT RS256 (golang-jwt) + bcrypt | — | Firebase Auth |
| **Config** | Viper + YAML | envconfig | hardcoded |
| **Validation** | go-playground/validator | — | manual checks |
| **Email** | GoMail | — | — |
| **File Storage** | AWS S3 / Cloudflare R2 | Supabase Storage | Local disk |
| **Search** | PostgreSQL FTS | Meilisearch | Elasticsearch |

### Infrastructure

| Layer | Primary Choice | Alternative | Avoid |
|-------|---------------|-------------|-------|
| **Monitoring** | Grafana + Prometheus | Datadog | — |
| **Logging** | Pino (frontend) / log/slog (Go) | zerolog | fmt.Println |
| **Testing** | Go testing + testify | — | — |
| **CI/CD** | GitHub Actions | — | Jenkins (legacy) |
| **Containerization** | Docker + Docker Compose | — | — |
| **Deployment** | Vercel (frontend) + Railway/Fly.io (backend) | AWS | — |
| **API Docs** | Swagger / swaggo | — | Postman collections only |
| **Hot Reload** | Air | — | manual restart |

---

## 🖥️ Frontend — Chọn đúng framework

### Decision Table

| Tiêu chí | Next.js 14 (App Router) | React + Vite (SPA) |
|----------|------------------------|--------------------|
| **Mục đích** | Landing page, marketing, blog | Admin panel, dashboard, internal tool |
| **SEO** | ✅ SSR/SSG — Google index tốt | ❌ SPA — khó SEO |
| **Lưu trữ** | Vercel (tối ưu nhất) | Cloudflare Pages, Netlify, S3 |
| **Performance** | Server Components — ít JS gửi về client | Client-side rendering |
| **Auth** | NextAuth.js | JWT stored in cookie/localStorage |
| **API** | API Routes hoặc Server Actions | Gọi backend REST riêng biệt |
| **Build complexity** | Cao hơn | Đơn giản hơn |

> **Rule**: Một project thường có **cả hai** — Next.js cho public site + React cho admin.

---

### Next.js — Landing Page / SEO Project

```bash
npx create-next-app@latest my-landing \
  --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
```

**Tại sao Next.js cho landing page:**
- Server-Side Rendering (SSR) → Google crawl được nội dung
- Static Site Generation (SSG) → build thành HTML tĩnh, lưu CDN, siêu nhanh
- Image optimization tự động (`next/image`)
- `<head>` metadata API tích hợp sẵn
- Incremental Static Regeneration (ISR) → cập nhật nội dung không rebuild toàn bộ

```tsx
// app/layout.tsx — SEO metadata
export const metadata: Metadata = {
  title: { default: 'My App', template: '%s | My App' },
  description: 'Mô tả trang chính',
  openGraph: { type: 'website', locale: 'vi_VN', url: 'https://myapp.com' },
};
```

**Folder structure (App Router)**
```
src/app/
├── (marketing)/          # Public pages (SSG/SSR)
│   ├── page.tsx          # Homepage
│   ├── about/page.tsx
│   ├── blog/
│   │   ├── page.tsx      # Blog list (SSG)
│   │   └── [slug]/page.tsx  # Blog post (ISR)
│   └── pricing/page.tsx
├── (auth)/               # Auth pages
│   ├── login/page.tsx
│   └── register/page.tsx
├── api/v1/               # API Routes
└── layout.tsx
```

---

### React + Vite — Admin / Dashboard Project

```bash
npx create-vite@latest my-admin -- --template react-ts
cd my-admin && npm install
```

**Tại sao React SPA cho admin:**
- Admin panel không cần SEO (đăng nhập mới vào được)
- SPA build đơn giản, deploy lên S3/Cloudflare Pages/Nginx
- Trạng thái phức tạp (table, filter, form) dễ quản lý hơn
- Hot reload nhanh hơn trong development

**Folder structure (Vite SPA)**
```
src/
├── pages/               # Các trang (react-router)
│   ├── Dashboard.tsx
│   ├── Users/
│   │   ├── UserList.tsx
│   │   └── UserDetail.tsx
│   └── Settings.tsx
├── components/
│   ├── layout/          # Sidebar, Header, Layout
│   └── ui/              # Shared UI components
├── features/            # Feature-based modules
│   └── users/
│       ├── api.ts       # TanStack Query hooks
│       ├── store.ts     # Zustand slice
│       └── types.ts
├── lib/                 # axios instance, utils
└── main.tsx
```

**Key Rules cho Admin:**
- Protected routes với `<AuthGuard>` component
- Role-based UI: `usePermission()` hook ẩn/hiện features
- Token refresh tự động trong axios interceptor

---

## 🗄️ Database — PostgreSQL + sqlc

### Why PostgreSQL
- ACID compliant, battle-tested
- Excellent JSON support (`jsonb`) — avoids needing MongoDB in most cases
- Full-text search built-in
- Row-level security for multi-tenant apps

### Why sqlc (not GORM)
- Type-safe Go code generated from SQL
- No runtime reflection overhead
- SQL is the source of truth
- Better performance than ORMs

### sqlc Setup
```bash
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
```

```yaml
# sqlc.yaml
version: "2"
sql:
  - engine: "postgresql"
    queries: "migrations/query/"
    schema: "migrations/init/"
    gen:
      go:
        package: "db"
        out: "internal/repo"
```

### SQL Schema Example
```sql
-- migrations/init/001_users.sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(100),
    password_hash VARCHAR(255),
    hidden_email VARCHAR(255),
    two_factor_enabled BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
```

### Query Example
```sql
-- migrations/query/users.sql
-- name: GetUserByEmail :one
SELECT * FROM users WHERE email = $1 LIMIT 1;

-- name: CreateUser :one
INSERT INTO users (email, password_hash)
VALUES ($1, $2)
RETURNING *;

-- name: UpdatePassword :exec
UPDATE users SET password_hash = $1, updated_at = NOW()
WHERE id = $2;
```

### Generate Go Code
```bash
sqlc generate
```

### Database Client Singleton
```go
// internal/repo/db.go
package repo

import (
    "database/sql"
    _ "github.com/lib/pq"
)

var DB *sql.DB

func InitDB(connStr string) error {
    var err error
    DB, err = sql.Open("postgres", connStr)
    if err != nil {
        return err
    }
    DB.SetMaxOpenConns(10)
    DB.SetMaxIdleConns(5)
    return DB.Ping()
}
```

### PostgreSQL Best Practices
- Use `SERIAL` or `uuid_generate_v4()` for primary keys
- Always add indexes on foreign keys and frequently queried columns
- Use `jsonb` columns for flexible/schema-less data
- Enable `pg_trgm` extension for fuzzy search
- Set `statement_timeout` and `lock_timeout` for long queries
- Use connection pooling (max 10-25 connections per instance)

---

## ⚡ Cache — Redis + go-redis

### Why Redis
- Sub-millisecond latency
- Supports strings, hashes, lists, sets, sorted sets, streams
- Built-in TTL, pub/sub, Lua scripts
- Powers caching + rate limiting + sessions + spam detection

### Redis Client Setup (Go)
```go
// global/global.go
package global

import (
    "github.com/redis/go-redis/v9"
)

var Cache *redis.Client

func InitRedis(redisURL string) {
    opt, _ := redis.ParseURL(redisURL)
    Cache = redis.NewClient(opt)
}
```

### Cache Helper (Go)
```go
// internal/repo/redis/cache.go
package redis

import (
    "context"
    "encoding/json"
    "time"

    "github.com/redis/go-redis/v9"
)

func GetOrSet[T any](ctx context.Context, client *redis.Client, key string, ttl time.Duration, fetcher func() (T, error)) (T, error) {
    var result T
    cached, err := client.Get(ctx, key).Result()
    if err == nil {
        json.Unmarshal([]byte(cached), &result)
        return result, nil
    }

    result, err = fetcher()
    if err != nil {
        return result, err
    }

    data, _ := json.Marshal(result)
    client.Set(ctx, key, data, ttl)
    return result, nil
}

func Invalidate(ctx context.Context, client *redis.Client, pattern string) error {
    keys, _ := client.Keys(ctx, pattern).Result()
    if len(keys) > 0 {
        return client.Del(ctx, keys...).Err()
    }
    return nil
}
```

### Spam Detection with Cuckoo Filter
```go
// internal/repo/redis/spam.go
func SpamUser(c *gin.Context, client *redis.Client, key string, threshold int) SpamResponse {
    ctx := c.Request.Context()
    ip := c.ClientIP()
    cacheKey := fmt.Sprintf("%s:%s", key, ip)

    count, _ := client.Incr(ctx, cacheKey).Result()
    if count == 1 {
        client.Expire(ctx, cacheKey, 15*time.Minute)
    }

    if count > int64(threshold) {
        ttl, _ := client.TTL(ctx, cacheKey).Result()
        return SpamResponse{IsSpam: true, ExpiredSpam: int(ttl.Seconds())}
    }
    return SpamResponse{IsSpam: false}
}
```

### Redis Key Naming → See `naming-conventions.md`
```
myapp:v1:user:123:profile       (TTL: 1h)
myapp:v1:session:abc123         (TTL: 7d)
myapp:v1:rate_limit:ip:...      (TTL: 15m)
myapp:v1:spam:login:ip:...      (TTL: 15m)
myapp:v1:cuckoo:email@test.com  (TTL: 48h)
```

---

## 📨 Queue — Chọn đúng loại

### Decision Table

| Tiêu chí | Redis Queue | RabbitMQ | Kafka |
|----------|-------------|----------|-------|
| **Khi dùng** | Jobs đơn giản, retry | Microservices, routing phức tạp | Event streaming, billions messages |
| **Throughput** | Trung bình | Cao | Cực cao (triệu msg/s) |
| **Persistence** | Redis TTL | Disk (durable) | Disk (log-based, immutable) |
| **Setup** | Redis có sẵn | Cài thêm RabbitMQ | Cài thêm Kafka + Zookeeper |
| **Retry** | Manual | ✅ Dead Letter Queue | ✅ Consumer offset |
| **Ordering** | ❌ Không đảm bảo | ✅ Per-queue | ✅ Per-partition |
| **Replay** | ❌ | ❌ | ✅ Có thể replay |

> **Rule**: Mặc định dùng **RabbitMQ** cho Go services.

### RabbitMQ — Default for Go (amqp091-go)
```go
// cmd/queue/main.go
package main

import (
    "log"
    amqp "github.com/rabbitmq/amqp091-go"
)

func main() {
    conn, _ := amqp.Dial(os.Getenv("RABBITMQ_URL"))
    defer conn.Close()

    ch, _ := conn.Channel()
    defer ch.Close()

    // Declare queue
    q, _ := ch.QueueDeclare(
        "email.send", // name
        true,         // durable
        false,        // delete when unused
        false,        // exclusive
        false,        // no-wait
        nil,          // arguments
    )

    // Consume messages
    msgs, _ := ch.Consume(q.Name, "", false, false, false, false, nil)

    for msg := range msgs {
        processEmail(msg.Body)
        msg.Ack(false)
    }
}
```

### Publishing Messages (Go)
```go
// internal/messaging/publisher.go
func PublishEmail(ch *amqp.Channel, email EmailPayload) error {
    body, _ := json.Marshal(email)
    return ch.PublishWithContext(
        context.Background(),
        "",           // exchange
        "email.send", // routing key
        false,        // mandatory
        false,        // immediate
        amqp.Publishing{
            DeliveryMode: amqp.Persistent,
            ContentType:  "application/json",
            Body:         body,
        },
    )
}
```

### Cron Jobs (Go)
```go
// cmd/cronjob/main.go
package main

import (
    "github.com/robfig/cron/v3"
)

func main() {
    c := cron.New()

    // Run every hour
    c.AddFunc("0 * * * *", func() {
        cleanupExpiredSessions()
    })

    // Run daily at midnight
    c.AddFunc("0 0 * * *", func() {
        generateDailyReport()
    })

    c.Start()
    select {} // block forever
}
```

### Queue Naming → See `naming-conventions.md`
```
RabbitMQ queue:     myapp.email.send
RabbitMQ exchange:  order.events (type: topic)
RabbitMQ DLQ:       myapp.email.send.dlq
Kafka topic:        user-events, order-events
```



## 📄 Documentation

### API Documentation — OpenAPI / Swagger
```bash
npm install swagger-ui-express @asteasolutions/zod-to-openapi
```

- Every API endpoint MUST have OpenAPI annotations
- Auto-generate from code (Zod schemas or JSDoc)
- Mount at `/api-docs`
- Keep `openapi.yaml` committed to repo

### Code Documentation
```ts
/**
 * Find a user by their email address.
 * @param email - The user's email (must be lowercase)
 * @returns The user object or null if not found
 * @throws {AppError} If database is unavailable
 */
async function findUserByEmail(email: string): Promise<User | null> {}
```

### README Template (mandatory for every service)
```markdown
# Service Name

## What it does (1-2 sentences)

## Tech Stack
- Runtime: Node.js 20 + TypeScript
- Framework: Next.js 14
- Database: PostgreSQL (Prisma)
- Cache: Redis

## Quick Start
\`\`\`bash
cp .env.example .env
npm install
npx prisma migrate dev
npm run dev
\`\`\`

## Environment Variables → see .env.example
## API Documentation → /api-docs
## Architecture → docs/architecture.md
```

### Architecture Diagrams (docs/architecture/)
- Use **Mermaid** for all diagrams (version-controlled, no external tools)
- Required diagrams: System context, Component diagram, Data flow, DB ERD

```mermaid
graph LR
  Client --> NextJS
  NextJS --> PostgreSQL
  NextJS --> Redis
  NextJS --> Queue[BullMQ Queue]
  Queue --> Worker[Background Worker]
```

---

## ✅ Technology Decision Process

When **proposing a new library or technology**, evaluate against these criteria:

| Criterion | Questions to ask |
|-----------|-----------------|
| **Necessity** | Does an approved alternative already solve this? |
| **Maintenance** | Stars > 1k? Last commit < 6 months? |
| **Bundle size** | Check bundlephobia.com — is it worth the KB? |
| **TypeScript** | Does it have native TS types? |
| **License** | Is it MIT/Apache? (No GPL in commercial products) |
| **Security** | `npm audit` — zero high/critical vulnerabilities |
| **Community** | Active issues/discussions? Stack Overflow answers? |

### Decision Template
```markdown
## Technology Decision: [Library Name]

**Problem**: What problem does this solve?
**Alternative evaluated**: What from the approved stack was considered?
**Why chosen**: Specific reason this is better for the use case
**Risk**: Known downsides or migration cost
**Decision**: ✅ Adopt / ❌ Reject
```
