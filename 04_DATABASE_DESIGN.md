# Database Design

The migrations create platform, master, transaction, stock and finance tables.

## Key invariants

- Tenant-scoped unique keys: item SKU, customer code, supplier code, warehouse code and document numbers.
- Stock is derived from `SUM(quantity_in - quantity_out)` in `stock_ledger`.
- Posted invoices retain original item pricing and tax values.
- Collection allocations cannot exceed invoice balance.
- Voucher lines cannot contain both debit and credit.
- Refresh tokens are stored as SHA-256 hashes and can be revoked.

## Main table groups

- Platform: `business_templates`, `modules`, `tenants`, `tenant_modules`, `tenant_settings`
- Security: `users`, `roles`, `permissions`, `user_roles`, `role_permissions`, `refresh_tokens`, `audit_logs`
- Masters: `branches`, `warehouses`, `items`, `customers`, `suppliers`, `routes`, `vehicles`
- Inventory: `stock_ledger`, `stock_balances`
- Purchase: `purchase_orders`, `purchase_order_items`, `grns`, `grn_items`
- Sales: `sales_orders`, `sales_order_items`, `invoices`, `invoice_items`, `sales_returns`, `collections`
- Finance: `chart_of_accounts`, `vouchers`, `voucher_lines`
- Distribution: `schemes`, `claims`
