# Universal ERP SaaS — Installable Core v1.2

![Go](https://img.shields.io/badge/Go-Backend-00ADD8?logo=go&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-TypeScript-000000?logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Deployment-2496ED?logo=docker&logoColor=white)

A configurable, multi-tenant ERP SaaS platform designed for FMCG and beverage distribution first, with reusable templates for wholesale, retail POS, manufacturing, construction, services, education, logistics, pharmacy distribution, and e-commerce.

The platform uses Go, Next.js/React TypeScript, PostgreSQL, Redis, and Docker Compose. It can be deployed through **Dokploy** or directly on an Ubuntu VPS.

## Repository setup

GitHub commands, repository description, topics, release instructions, and secret-safety checks are included in:

- [`GITHUB_UPLOAD_COMMANDS.md`](GITHUB_UPLOAD_COMMANDS.md)
- [`GITHUB_REPOSITORY_DETAILS.md`](GITHUB_REPOSITORY_DETAILS.md)

## Deployment choices

- **Dokploy:** use `docker-compose.dokploy.yml` and follow [`DOKPLOY_INSTALLATION.md`](DOKPLOY_INSTALLATION.md).
- **Direct VPS with HTTPS:** use `docker-compose.https.yml` and the installation scripts documented below.
- **Local/pilot HTTP deployment:** use `docker-compose.yml` only for controlled testing.


## Pinned runtime baseline

- Go 1.26
- Gin 1.12
- PostgreSQL 17
- Redis 7
- Next.js 16 with React 19 and TypeScript 5.9
- Node.js 22 container runtime
- Caddy 2.11 for automatic HTTPS

Open `UniversalERP.code-workspace` in VS Code/Codex, or use **Open Folder** in Visual Studio. CI and dependency-update definitions are included under `.github/`.

## Implemented application scope

### SaaS platform

- Multi-tenant company records and tenant-aware API access
- Business templates and per-company module activation
- Company JSON settings, subscription/trial fields and tenant onboarding
- JWT access/refresh authentication with refresh-token rotation
- Browser tokens held in Secure, HttpOnly, SameSite cookies through the Next.js BFF proxy (not localStorage)
- Password hashing, login rate limiting and logout token revocation
- Role-based permissions, users, roles and role assignment
- Audit log service for sensitive operations
- Security headers, CORS allow-list and request size limits

### Master data

- Branches and warehouses
- Items/SKUs, categories, multiple UOM metadata, pricing and tax
- Batch, expiry and serial-control flags
- Customers/outlets with credit limits and payment terms
- Suppliers
- Routes and delivery vehicles

### Inventory and warehouse

- Perpetual stock ledger
- Warehouse/item stock balances
- Manual stock adjustments
- Batch and expiry validation
- Expiry/near-expiry report
- Inter-warehouse stock transfers with draft, dispatch and receive stages
- FEFO batch selection during invoice creation

### Purchasing

- Purchase orders and line items
- Approval workflow
- Partial and full GRN receiving
- Batch/expiry receiving
- Purchase tax capture
- Inventory, input-tax and accounts-payable voucher posting

### Sales, returns and recovery

- Sales orders, line pricing, discounts and tax
- Credit-limit and overdue exposure checks
- Approval and invoice conversion
- Stock deduction and COGS posting
- Invoice-wise collections and unallocated customer credits
- Customer-credit application against invoices
- Sales returns with stock, tax, receivable and COGS reversal
- Customer refunds against available customer credits

### Distribution

- Route and vehicle masters
- Invoice-based delivery runs
- Load sheet, dispatch, delivered/failed confirmation and route closing
- Scheme master/rule storage
- Claims creation, approval, partial settlement and final settlement

### Financial accounting and reporting

- Four-level chart-of-accounts foundation
- Automatic double-entry vouchers for GRN, sales, returns, collections, credit applications and refunds
- Manual balanced journal vouchers
- Trial balance
- General ledger
- Customer/supplier party ledger
- Profit and loss
- Balance sheet with current earnings
- Receivables aging
- Tax summary

### Web application and operations

- Responsive Next.js TypeScript administration UI
- Dashboard, masters, inventory, purchase, sales, distribution, finance, users and settings pages
- Dockerized Go API, Next.js frontend, PostgreSQL and Redis
- Nginx HTTP deployment and Caddy automatic-HTTPS deployment
- Embedded database migrations and FMCG demo bootstrap
- Backup, restore, update and validation scripts
- Codex/Copilot project instructions and extension prompts

## Scope and acceptance statement

This ZIP is an installable **ERP core release**, not a statement that every industry-specific enterprise module is fully implemented. POS hardware, manufacturing MRP/BOM execution, payroll, school/LMS operations, offline mobile order booking, true van-stock reconciliation, EDI, bank integrations and country-specific e-invoicing remain separate product phases. They are included in the architecture and extension roadmap, but must be developed and accepted for each client/country.

No responsible software vendor can promise “zero errors” without deploying in the target environment and completing QA/UAT. This package therefore includes validation and production checklists. Run them before live financial use.

## Recommended Hostinger production installation with HTTPS

### Requirements

- Ubuntu 22.04 or 24.04 VPS
- A domain/subdomain pointing to the VPS public IP
- Docker Engine and Docker Compose plugin
- Ports 80 and 443 open
- Recommended pilot size: 4 vCPU, 8 GB RAM, 80 GB+ NVMe

### Install

```bash
unzip universal_erp_saas_installable.zip
cd universal_erp_saas_installable
chmod +x scripts/*.sh
./scripts/generate_env.sh
nano .env
```

In `.env`, set at minimum:

```text
DOMAIN=erp.yourdomain.com
ACME_EMAIL=admin@yourdomain.com
ALLOWED_ORIGINS=https://erp.yourdomain.com
BOOTSTRAP_TENANT_NAME=Your Company Name
BOOTSTRAP_ADMIN_EMAIL=your-admin@yourdomain.com
```

Then run:

```bash
./scripts/install_https.sh
```

Open:

```text
https://erp.yourdomain.com
```

Login with:

```text
Tenant slug: value of BOOTSTRAP_TENANT_SLUG
Email: value of BOOTSTRAP_ADMIN_EMAIL
Password: generated/displayed by scripts/generate_env.sh
```

After the first successful login and creation of permanent administrators, set:

```text
ENABLE_BOOTSTRAP=false
```

Then run:

```bash
./scripts/update_https.sh
```

## HTTP/IP-only pilot installation

For a temporary private pilot without a domain:

```bash
cp .env.example .env
nano .env
# Replace all CHANGE_THIS values and set ALLOWED_ORIGINS=http://SERVER_IP
./scripts/install.sh
```

Open `http://SERVER_IP/`. Do not use plain HTTP for production credentials or financial data.

## Operations

```bash
# HTTPS deployment status and logs
docker compose -f docker-compose.https.yml ps
docker compose -f docker-compose.https.yml logs -f api
docker compose -f docker-compose.https.yml logs -f frontend

# Back up the database
./scripts/backup.sh

# Validate source on a workstation that has Go, Node and Docker
./scripts/validate.sh

# Smoke-test a running HTTP deployment
BASE_URL=http://SERVER_IP ./scripts/smoke_test.sh
```

## Development

Backend:

```bash
cd backend
go mod tidy
go test ./...
go run ./cmd/api
```

Frontend:

```bash
cd frontend
npm install
npm run build
npm run dev
```

## Documentation order

1. `docs/00_COMPLETE_SYSTEM_DESIGN.md`
2. `docs/01_SYSTEM_ARCHITECTURE.md`
3. `docs/02_MODULE_CATALOG.md`
4. `docs/03_BUSINESS_WORKFLOWS.md`
5. `docs/04_DATABASE_DESIGN.md`
6. `docs/05_API_REFERENCE.md`
7. `docs/06_SECURITY_AND_COMPLIANCE.md`
8. `docs/07_HOSTINGER_VPS_INSTALLATION.md`
9. `docs/08_TEST_AND_RELEASE_PLAN.md`
10. `docs/09_PRODUCTION_CHECKLIST.md`
11. `docs/10_EXTENSION_ROADMAP.md`
12. `RELEASE_NOTES.md`
13. `VALIDATION_REPORT.md`
14. `INSTALLATION_CHECKLIST.md`

Read the documentation before changing tenant isolation, inventory posting or accounting logic.

## Dokploy deployment

For Dokploy, use `docker-compose.dokploy.yml` and follow `DOKPLOY_INSTALLATION.md`. Do not use the direct-VPS Nginx/Caddy Compose files inside Dokploy.
