# Codex / Copilot Project Instructions

## Non-negotiable architecture rules

1. Go backend, Next.js TypeScript frontend, PostgreSQL source of truth, Redis cache only.
2. Every business query must be filtered by `tenant_id` obtained from authenticated JWT claims.
3. Never accept a tenant ID from request JSON for normal tenant operations.
4. Financial and stock postings must run inside PostgreSQL transactions.
5. Never update posted ledger entries. Reverse them with a new correcting transaction.
6. Use decimal values; never use float64 for money or quantity calculations.
7. Add database changes only through numbered SQL migrations.
8. Add permissions for every new write/read capability and enforce them at route level.
9. Preserve audit logging for create, update, approve, post, reverse and delete actions.
10. Do not store financial records in Redis. Redis may cache summaries and sessions only.

## Required workflow for every task

1. Read relevant documents under `docs/`.
2. Write or update migration first.
3. Implement service logic and transaction boundaries.
4. Add API handler and permission middleware.
5. Add frontend screen.
6. Add tests for tenant isolation, validation, authorization and posting balance.
7. Run `gofmt`, `go test ./...`, `npm run build`, and Docker health checks.
8. Update API and module documentation.

## Current highest-priority extensions

1. Mobile/offline order-booking synchronization and field-force GPS/PJP execution.
2. Advanced automatic scheme calculation, promotional budget consumption and principal claim linkage.
3. Bank reconciliation, cheque lifecycle, cash deposit and payment-gateway integrations.
4. Retail POS, manufacturing MRP/BOM, payroll, school/LMS and other template-specific execution modules.
5. Country-specific e-invoicing/tax connectors, EDI and third-party logistics integrations.
6. Centralized observability, off-server backups, disaster recovery drills and load testing.
