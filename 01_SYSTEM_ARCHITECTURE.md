# System Architecture

## Deployment topology

```text
Browser / Mobile App
        |
        v
Nginx reverse proxy and rate limiting
        |
        +--> Next.js TypeScript frontend
        |
        +--> Go REST API
                 |
                 +--> PostgreSQL: authoritative transactions and ledgers
                 +--> Redis: cache, rate/session support and future job queues
```

## Multi-tenancy

The initial model is a shared database with `tenant_id` on every business table. The JWT contains the tenant ID. API handlers obtain it from the authenticated context and include it in every query. Enterprise customers can later be moved to dedicated databases without changing module contracts.

## Backend layers

- `cmd/api`: process startup and graceful shutdown
- `internal/config`: environment configuration
- `internal/database`: PostgreSQL pool
- `migrations`: embedded idempotent schema migrations
- `internal/auth`: passwords, JWT and refresh tokens
- `internal/middleware`: authentication, permissions and request context
- `internal/modules`: module handlers and business transactions
- `internal/httpx`: consistent API responses

## Financial integrity

- Monetary fields use PostgreSQL `NUMERIC` and Go decimal values.
- Vouchers must have equal debit and credit totals.
- Invoice and collection posting is transactional.
- Stock entries are append-only ledger records.
- Document sequences are transaction-safe per tenant and month.
