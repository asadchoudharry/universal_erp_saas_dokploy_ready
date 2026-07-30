# Complete System Design

## 1. Product definition

Universal ERP SaaS is a modular, multi-tenant business platform. Each subscribing company receives an isolated tenant, configurable modules, company settings, branches, users, permissions and transactions. The first operational template is FMCG/beverage distribution, while the architecture allows additional business templates without duplicating the platform.

## 2. Product goals

1. Preserve financial and stock integrity through transactional PostgreSQL workflows.
2. Prevent one company from reading or changing another company's information.
3. Allow a SaaS operator to create tenants and select a business template.
4. Allow tenant administrators to activate modules and configure business rules.
5. Support desktop/browser users today and mobile/offline clients through the same API later.
6. Run on one Hostinger VPS for pilot use and scale into separated services when load requires it.

## 3. Technology decisions

| Layer | Technology | Purpose |
|---|---|---|
| Web UI | Next.js, React, TypeScript | Responsive administration and transaction UI |
| API | Go 1.23, Gin | Fast stateless REST services |
| Operational database | PostgreSQL 17 | Relational integrity, transactions, financial data |
| Cache | Redis 7 | Login throttling, module cache and short-lived state |
| Reverse proxy | Caddy for production, Nginx for HTTP pilot | TLS, routing and response security |
| Deployment | Docker Compose | Repeatable VPS installation |
| Authentication | JWT access + rotating refresh tokens | Stateless API authentication |
| Authorization | RBAC permissions + tenant module checks | Feature and action-level access |

## 4. Logical architecture

```text
Browser / future mobile client
             |
       HTTPS / TLS
             |
        Caddy proxy
       /           \
Next.js frontend   Go REST API
                       |
        +--------------+---------------+
        |                              |
   PostgreSQL                       Redis
source of truth              cache/rate limiting
```

The browser calls same-origin `/api/v1/...` endpoints. Caddy/Nginx routes API traffic to Go and application pages to Next.js. Database and Redis ports are not exposed publicly.

## 5. Multi-tenancy model

The initial release uses a shared PostgreSQL database with `tenant_id` on every tenant-owned root record. API identity contains the tenant ID. Handlers use that tenant ID in reads, updates and deletes. Related child records are reached through tenant-owned parent records. High-value customers can later be moved to a dedicated database using the same domain contracts.

Core tenant controls:

- Unique tenant slug used during login
- Tenant status and trial expiration fields
- Company-specific enabled modules
- Company-specific JSON settings
- Tenant-scoped users, roles, masters and transactions
- Audit entries containing tenant and user identifiers

## 6. Identity and access model

### Authentication

1. User submits tenant slug, email and password.
2. Redis rate-limits repeated login attempts.
3. Password is checked with bcrypt.
4. API issues a short-lived access token and long-lived refresh token.
5. Only a hash of the refresh token is stored.
6. Refresh use is atomic: the old token is revoked when a new pair is issued.
7. Logout revokes the refresh token.

### Authorization

The request must pass all applicable checks:

1. Valid access token
2. Active user and tenant
3. Enabled tenant module
4. Required action permission
5. Tenant ownership of requested records
6. Valid transaction status transition

Example permissions:

```text
masters.read, masters.manage
inventory.read, inventory.manage
purchase.read, purchase.manage
sales.read, sales.manage
finance.read, finance.manage
settings.read, settings.manage
users.read, users.manage
reports.read
```

## 7. Module architecture

### Platform modules

- SaaS tenants
- Business templates
- Module registry
- Tenant settings
- Authentication
- Users, roles and permissions
- Audit logs

### Shared ERP modules

- Master data
- Inventory and warehouse
- Purchasing and GRN
- Sales, invoice and return
- Collections and customer credits
- Financial accounting and tax
- Reports and dashboard

### Distribution modules

- Routes
- Vehicles
- Delivery runs/load sheets
- Schemes
- Claims and settlements

### Planned vertical modules

- POS and cash register
- Manufacturing/MRP/BOM/QC
- Projects/BOQ/progress billing
- School/LMS
- Fleet/trips/fuel/maintenance
- E-commerce/marketplace integrations
- HR/payroll

## 8. Business templates

| Template | Default operational focus |
|---|---|
| FMCG / beverage distribution | Batch/expiry, route sales, delivery, schemes, recovery, claims |
| Wholesale trading | Purchase, inventory, sales, collections and finance |
| Retail POS | Branch stock, barcode, POS, cash closing and loyalty |
| Manufacturing | Raw material, BOM, work orders, production and QC |
| Construction | Projects, BOQ, site inventory, subcontractors and billing |
| Services | CRM/projects/tasks/time/service invoice |
| School/LMS | Students, fees, attendance, exams and learning |
| Transport/logistics | Fleet, trips, drivers, fuel and billing |
| Pharmacy distribution | Batch, expiry, FEFO, controlled sales and returns |
| E-commerce | Products, orders, allocation, shipping, payment and returns |

Templates activate existing modules; they do not copy source code. Tenant module records may be changed later by an authorized administrator.

## 9. Core data design

### Platform

```text
business_templates -> template_modules -> modules
tenants -> tenant_modules
tenants -> tenant_settings
tenants -> users -> user_roles -> roles -> role_permissions -> permissions
users -> refresh_tokens
tenants/users -> audit_logs
```

### Masters

```text
tenant -> branches -> warehouses -> warehouse_bins
tenant -> item_categories -> items
tenant -> customers -> routes
tenant -> suppliers
tenant -> vehicles
```

### Purchase-to-stock

```text
purchase_orders -> purchase_order_items
purchase_orders -> grns -> grn_items
GRN -> stock_ledger entries
GRN -> posted voucher -> voucher_lines
```

### Order-to-cash

```text
sales_orders -> sales_order_items
sales_order -> invoice -> invoice_items
invoice -> stock_ledger outbound entries
invoice -> posted sales/COGS voucher
collections -> collection_allocations -> invoices
customer_credits -> credit applications/refund allocations
sales_returns -> sales_return_items
```

### Distribution

```text
routes + vehicles + invoices -> delivery_runs -> delivery_run_invoices
schemes contain structured JSON rules
claims track approval and settlement progress
```

### Finance

```text
chart_of_accounts
vouchers -> voucher_lines
voucher lines may reference customer or supplier control accounts
```

Money uses PostgreSQL `NUMERIC`, never floating-point types. Business document numbers use tenant/document/period sequences.

## 10. Inventory accounting model

The immutable `stock_ledger` is the inventory source of truth. Each record contains tenant, warehouse, item, transaction type, document reference, batch, expiry, in/out quantity and unit cost. Current balances are summarized by the `stock_balances` view.

Rules:

- Posted GRN produces inbound stock.
- Invoice produces outbound stock.
- Return produces inbound stock.
- Transfer dispatch produces source outbound stock.
- Transfer receipt produces destination inbound stock.
- Manual adjustment requires inventory-manage permission.
- Negative stock is blocked unless warehouse policy explicitly permits it.
- Batch/expiry fields are required when the item control flags require them.
- Invoicing selects eligible batches in FEFO order.

## 11. Financial posting design

Every operational posting and its accounting voucher are committed in one PostgreSQL transaction. If any accounting line fails, the entire operational action rolls back.

Default chart:

```text
1000 Cash
1010 Bank
1100 Accounts Receivable
1200 Inventory
1300 Input Tax
2000 Accounts Payable
2100 Output Tax
3000 Equity
4000 Sales Revenue
4100 Sales Returns / contra income
5000 Cost of Goods Sold
6000 Operating Expenses
```

Posting patterns:

- GRN: Dr Inventory, Dr Input Tax, Cr Accounts Payable
- Invoice: Dr Accounts Receivable, Cr Sales, Cr Output Tax; Dr COGS, Cr Inventory
- Collection: Dr Cash/Bank, Cr Accounts Receivable
- Sales return: Dr Sales Returns, Dr Output Tax reversal, Cr Receivable; Dr Inventory, Cr COGS
- Credit application: Dr customer credit/control settlement, Cr invoice receivable through the configured posting logic
- Customer refund: Dr customer credit/liability settlement, Cr Cash/Bank

Manual vouchers must balance before insertion.

## 12. Workflow/state rules

### Purchase

```text
draft -> approved -> partially_received -> received
```

Receiving cannot exceed the remaining purchase quantity.

### Sales

```text
draft -> approved -> invoiced
```

Approval checks customer exposure. Invoicing checks stock and allocates batch quantities.

### Stock transfer

```text
draft -> dispatched -> received
```

Only dispatch deducts source stock. Only receive adds destination stock.

### Delivery run

```text
planned -> dispatched -> closed
```

Every assigned invoice must be confirmed delivered or failed before closing.

### Claim

```text
draft -> approved -> partially_settled -> settled
```

Settlement cannot exceed the remaining approved amount.

## 13. API conventions

- Base path: `/api/v1`
- JSON request and response bodies
- UUID resource identifiers
- Pagination for high-volume lists
- Standard HTTP response codes
- Request ID returned in headers
- Authentication via `Authorization: Bearer <token>`
- Public endpoints limited to login, refresh, logout, template list and health

## 14. Frontend design

The current frontend is an administration and transaction console. It contains reusable list, CRUD, JSON-action and reporting components. Navigation is grouped by platform, masters, inventory, purchase, sales, distribution, finance and settings.

Next UI phases should replace generic JSON-action forms with role-specific guided forms for:

- Purchase order/GRN
- Sales order/invoice
- Collection allocation
- Delivery run and proof of delivery
- Scheme rule builder
- Claims approval
- Voucher entry

## 15. Deployment design

### Pilot

One Hostinger VPS runs five containers on an internal Docker network:

- Caddy or Nginx
- Next.js frontend
- Go API
- PostgreSQL
- Redis

Only ports 80/443 are public. Database volumes persist outside containers.

### Scale path

1. Increase VPS resources.
2. Separate PostgreSQL and backups.
3. Add read replicas/reporting store.
4. Store documents in S3-compatible object storage.
5. Run multiple stateless API/frontend replicas behind a proxy.
6. Add a job queue/worker and centralized observability.
7. Move large enterprise tenants to dedicated databases.

Kubernetes is not required for the first production release.

## 16. Security and compliance controls

Included controls:

- Bcrypt passwords
- Signed JWT tokens
- Rotating/revocable refresh tokens
- Login throttling
- RBAC
- Module gates
- Tenant-scoped queries
- CORS allow-list
- TLS deployment
- Security headers
- Input validation
- SQL parameters
- Transactional posting
- Audit logs
- Non-root application containers
- Database/Redis not publicly exposed
- Backup/restore scripts

Organizational controls still required for SOC 2/GDPR readiness:

- Written policies and access reviews
- Incident response
- Vendor management
- Backup restore evidence
- Data-retention/deletion policy
- Privacy notices and lawful basis
- Vulnerability scanning and penetration tests
- Change/release approvals

## 17. Quality strategy

Required release gates:

1. Go format, dependency resolution and unit/integration tests
2. Next.js TypeScript production build
3. Migration test on an empty PostgreSQL instance
4. Upgrade test from the previous release
5. Docker Compose validation
6. Authentication and permission tests
7. Cross-tenant isolation tests
8. Purchase/GRN and sales/invoice stock tests
9. Double-entry balance tests
10. Backup and restore test
11. Client UAT and country tax/invoice acceptance

## 18. Known extension boundaries

The following are intentionally documented but not represented as complete operational modules in this release:

- Android offline PJP/order-booking synchronization
- GPS/geofencing and live field-force monitoring
- True van warehouse/load/return/cash-close reconciliation
- Advanced automatic promotion evaluation and claim generation
- Cheque lifecycle and bank statement reconciliation
- EDI, shipping and payment gateway adapters
- Manufacturing, POS, school, fleet and construction execution modules
- Local statutory e-invoicing connectors

These must be implemented as dedicated modules without changing the core tenant, inventory and accounting contracts.
