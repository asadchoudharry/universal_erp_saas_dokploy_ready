# Installation Checklist

## Before installation

- Ubuntu 22.04/24.04 VPS prepared.
- DNS A/AAAA record points the ERP domain to the VPS.
- TCP ports 22, 80 and 443 are allowed; database/cache ports are not publicly exposed.
- Docker Engine and Docker Compose plugin installed.
- At least 4 vCPU, 8 GB RAM and 80 GB storage allocated for a pilot.
- A separate off-server backup location has been selected.

## Install

```bash
unzip universal_erp_saas_installable.zip
cd universal_erp_saas_installable
chmod +x scripts/*.sh
./scripts/generate_env.sh
nano .env
./scripts/install_https.sh
```

Update at least `DOMAIN`, `ACME_EMAIL`, company identity and administrator email before running the installer.

## First login

Use the tenant slug and administrator email from `.env`, with the generated administrator password displayed by `generate_env.sh`.

Immediately:

1. Change the administrator password.
2. Create a named permanent administrator.
3. Verify roles and permissions.
4. Set `ENABLE_BOOTSTRAP=false`.
5. Run `./scripts/update_https.sh`.
6. Create and verify a backup.

## Pilot acceptance

- Create branches and warehouses.
- Verify categories, items, UOM conversions and tax rates.
- Verify customer credit limits and routes.
- Receive a test PO through GRN.
- Create a test sales order, approve and invoice it.
- Verify inventory quantities and weighted-average cost.
- Record a collection, return and refund.
- Verify trial balance and party ledgers balance.
- Test user permission denial and tenant isolation.
