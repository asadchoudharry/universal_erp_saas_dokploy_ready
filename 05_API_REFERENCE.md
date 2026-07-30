# API Reference Summary

Base URL: `/api/v1`

All secured endpoints require:

```http
Authorization: Bearer <access_token>
Content-Type: application/json
```

## Public and authentication

- `GET /health`
- `GET /api/v1/business-templates`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/refresh`
- `POST /api/v1/auth/logout`
- `GET /api/v1/me`
- `POST /api/v1/auth/change-password`


## Browser backend-for-frontend routes

The Next.js web application uses Secure/HttpOnly cookies instead of exposing bearer tokens to browser JavaScript:

- `POST /api/session/login`
- `POST /api/session/logout`
- `/api/backend/{api-path}` proxies authenticated requests to `/api/v1/{api-path}` and refreshes tokens server-side.

External integrations may call the Go API directly with bearer tokens.

## SaaS platform

- `GET /api/v1/platform/tenants`
- `POST /api/v1/platform/tenants`
- `PUT /api/v1/platform/tenants/{id}/status`
- `GET /api/v1/platform/tenants/{id}/modules`
- `PUT /api/v1/platform/tenants/{id}/modules/{code}`
- `GET /api/v1/platform/modules`
- `GET /api/v1/platform/tenant-modules`
- `PUT /api/v1/platform/tenant-modules/{code}`
- `GET /api/v1/platform/settings`
- `PUT /api/v1/platform/settings/{key}`

## Users and RBAC

- `GET /api/v1/rbac/users`
- `POST /api/v1/rbac/users`
- `GET /api/v1/rbac/roles`
- `POST /api/v1/rbac/roles`
- `PUT /api/v1/rbac/users/{id}/roles`

## Masters

- `GET/POST /api/v1/masters/branches`
- `PUT/DELETE /api/v1/masters/branches/{id}`
- `GET/POST /api/v1/masters/warehouses`
- `PUT/DELETE /api/v1/masters/warehouses/{id}`
- `GET/POST /api/v1/masters/item-categories`
- `PUT/DELETE /api/v1/masters/item-categories/{id}`
- `GET/POST /api/v1/masters/items`
- `GET/PUT/DELETE /api/v1/masters/items/{id}`
- `GET/POST /api/v1/masters/customers`
- `PUT/DELETE /api/v1/masters/customers/{id}`
- `GET/POST /api/v1/masters/suppliers`
- `PUT/DELETE /api/v1/masters/suppliers/{id}`

## Inventory

- `GET /api/v1/inventory/balances`
- `GET /api/v1/inventory/ledger`
- `GET /api/v1/inventory/expiry`
- `POST /api/v1/inventory/adjustments`
- `GET/POST /api/v1/inventory/transfers`
- `POST /api/v1/inventory/transfers/{id}/dispatch`
- `POST /api/v1/inventory/transfers/{id}/receive`

## Purchase

- `GET/POST /api/v1/purchases`
- `POST /api/v1/purchases/{id}/approve`
- `POST /api/v1/purchases/{id}/grn`

## Sales, returns and recovery

- `GET/POST /api/v1/sales/orders`
- `POST /api/v1/sales/orders/{id}/approve`
- `POST /api/v1/sales/orders/{id}/invoice`
- `GET /api/v1/sales/invoices`
- `GET/POST /api/v1/sales/returns`
- `GET/POST /api/v1/sales/collections`
- `GET /api/v1/sales/credits`
- `POST /api/v1/sales/credits/{id}/apply`
- `GET/POST /api/v1/sales/refunds`

## Finance and reports

- `GET /api/v1/finance/accounts`
- `GET/POST /api/v1/finance/vouchers`
- `GET /api/v1/finance/trial-balance`
- `GET /api/v1/finance/general-ledger`
- `GET /api/v1/finance/party-ledger`
- `GET /api/v1/finance/profit-loss`
- `GET /api/v1/finance/balance-sheet`
- `GET /api/v1/finance/receivables-aging`
- `GET /api/v1/finance/tax-summary`

## Distribution

- `GET/POST /api/v1/distribution/routes`
- `GET/POST /api/v1/distribution/vehicles`
- `GET/POST /api/v1/distribution/delivery-runs`
- `GET /api/v1/distribution/delivery-runs/{id}/load-sheet`
- `POST /api/v1/distribution/delivery-runs/{id}/dispatch`
- `POST /api/v1/distribution/delivery-runs/{id}/confirm`
- `POST /api/v1/distribution/delivery-runs/{id}/close`
- `GET/POST /api/v1/distribution/schemes`
- `GET/POST /api/v1/distribution/claims`
- `POST /api/v1/distribution/claims/{id}/approve`
- `POST /api/v1/distribution/claims/{id}/settle`

## Dashboard

- `GET /api/v1/dashboard/summary`

Use `api_examples.http` for editable request examples. API errors use an `error` message and may include `details` and a request identifier.
