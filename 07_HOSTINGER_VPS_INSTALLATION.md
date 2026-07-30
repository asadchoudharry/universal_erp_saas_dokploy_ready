# Hostinger VPS Installation

## 1. Provision the server

- Ubuntu 22.04 or 24.04
- 4 vCPU, 8 GB RAM and 80 GB+ storage for pilot use
- Configure SSH keys and disable password SSH after verification
- Allow inbound TCP 22 from trusted IPs and TCP/UDP 80/443 publicly
- Point an A record such as `erp.example.com` to the VPS IP

## 2. Install Docker

Use Docker's official Ubuntu repository or Hostinger Docker Manager. Confirm:

```bash
docker --version
docker compose version
```

## 3. Upload and extract

```bash
sudo mkdir -p /opt/universal-erp
sudo chown "$USER":"$USER" /opt/universal-erp
cd /opt/universal-erp
unzip universal_erp_saas_installable.zip
cd universal_erp_saas_installable
chmod +x scripts/*.sh
```

## 4. Create secure configuration

```bash
./scripts/generate_env.sh
nano .env
```

Set:

```text
DOMAIN=erp.example.com
ACME_EMAIL=admin@example.com
ALLOWED_ORIGINS=https://erp.example.com
BOOTSTRAP_TENANT_NAME=Your Company
BOOTSTRAP_TENANT_SLUG=your-company
BOOTSTRAP_ADMIN_EMAIL=admin@example.com
```

Store the generated admin password in a password manager. Never commit `.env`.

## 5. Install with automatic TLS

```bash
./scripts/install_https.sh
```

Caddy obtains and renews the certificate automatically. Check:

```bash
docker compose -f docker-compose.https.yml ps
docker compose -f docker-compose.https.yml logs -f caddy
docker compose -f docker-compose.https.yml logs -f api
```

Open `https://YOUR_DOMAIN` and log in with the configured tenant slug and administrator account.

## 6. Post-installation

1. Change the bootstrap administrator password.
2. Create a named administrator for each responsible person.
3. Set `ENABLE_BOOTSTRAP=false`.
4. Run `./scripts/update_https.sh`.
5. Test `./scripts/backup.sh`.
6. Copy backups to a separate encrypted/off-site location.
7. Test restoration on a non-production server.
8. Configure disk, memory, container, HTTP and database monitoring.

## 7. Update

```bash
cd /opt/universal-erp/universal_erp_saas_installable
# replace source with the approved release
./scripts/update_https.sh
```

Database migrations run during API startup and are recorded in `schema_migrations`. Always back up before updating.

## 8. Rollback

- Keep the previous source release and image tags.
- Restore application code first when the release is backward compatible.
- Restore a database backup only after confirming migration incompatibility and accepting data loss since that backup.
- Record the incident and rollback decision.

## 9. HTTP-only pilot

`./scripts/install.sh` starts the Nginx HTTP stack for private testing. It is not approved for production credentials, personal data or financial data.
