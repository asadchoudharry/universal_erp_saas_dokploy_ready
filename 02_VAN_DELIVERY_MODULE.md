# Codex Task 02 — Van Loading and Delivery

Implement the full FMCG workflow:

Approved sales orders -> pick list -> van load -> dispatch -> delivery confirmation -> shortage/return -> invoice -> collection -> route close.

Requirements:

- Add migrations for van loads, load items, deliveries, delivery items, route sessions and vehicle stock ledger.
- Prevent duplicate allocation and over-loading.
- Use transactions and row locks.
- Preserve batch/expiry traceability.
- Add permissions and audit logs.
- Add API endpoints and Next.js screens.
- Add tests for partial delivery, shortage, return and route reconciliation.
