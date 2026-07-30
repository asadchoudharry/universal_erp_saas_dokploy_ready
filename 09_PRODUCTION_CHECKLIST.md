# Production Checklist

## Infrastructure

- [ ] Domain A record points to the VPS
- [ ] SSH key authentication works and root/password SSH is restricted
- [ ] Firewall exposes only required ports
- [ ] Docker and Compose versions are supported
- [ ] VPS has adequate CPU, memory, disk and inode capacity
- [ ] Server time synchronization and timezone are correct

## Secrets and identity

- [ ] Database, Redis, JWT and bootstrap passwords are random and unique
- [ ] `.env` is not committed or shared by email/chat
- [ ] HTTPS certificate is valid and automatic renewal is verified
- [ ] Exact `ALLOWED_ORIGINS` is configured
- [ ] Bootstrap is disabled after initial onboarding
- [ ] Named administrator accounts replace shared credentials
- [ ] Role and permission review is signed off

## Application verification

- [ ] Health endpoint reports database and Redis as healthy
- [ ] Login, refresh, logout and password change tested
- [ ] Disabled modules are inaccessible
- [ ] Cross-tenant access attempts are rejected
- [ ] Branch, warehouse, item, customer and supplier CRUD tested
- [ ] Purchase approval and partial/full GRN tested
- [ ] Batch/expiry validation tested
- [ ] Stock adjustment and transfer tested
- [ ] Sales approval, credit check and FEFO invoice tested
- [ ] Return, collection, credit application and refund tested
- [ ] Delivery run and claim lifecycle tested
- [ ] Trial balance remains balanced after every posting scenario
- [ ] P&L, balance sheet, ledger, aging and tax reports reconciled

## Data protection and operations

- [ ] Daily database backup scheduled
- [ ] Backups are encrypted and copied off the VPS
- [ ] Restore test completed and recorded
- [ ] Log retention and rotation configured
- [ ] Uptime, response time, errors, CPU, memory, disk and database monitored
- [ ] Incident contacts and escalation process documented
- [ ] Data retention/deletion policy approved
- [ ] Privacy notice and access-control policy approved

## Release acceptance

- [ ] Backend tests pass
- [ ] Frontend production build passes
- [ ] Empty-database migration test passes
- [ ] Upgrade migration test passes
- [ ] Security scan and dependency review completed
- [ ] Penetration test completed for public launch
- [ ] Country tax and invoice formats approved by qualified advisers
- [ ] Client UAT completed
- [ ] Go-live and rollback approvals signed
