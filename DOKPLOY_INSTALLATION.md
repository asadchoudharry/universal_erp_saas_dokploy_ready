# Dokploy Deployment Guide

## Important

Use **Docker Compose** mode, not Docker Stack/Swarm mode. The application is built from the repository and uses PostgreSQL and Redis named volumes.

Do not deploy `docker-compose.yml` or `docker-compose.https.yml` in Dokploy. Those files include Nginx/Caddy for direct VPS installation. Dokploy already provides Traefik, domain routing, and Let's Encrypt.

Use:

```
docker-compose.dokploy.yml
```

## 1. Put the source in Git

Extract the ZIP and push the complete project to a private GitHub, GitLab, Gitea, or other Git repository. Do not commit `.env` or real passwords.

## 2. Create the Compose service

In Dokploy:

1. Create Project.
2. Create Environment, normally `production`.
3. Add Service > Docker Compose.
4. Select Git provider and repository.
5. Select the production branch.
6. Compose type: `Docker Compose`.
7. Compose path: `docker-compose.dokploy.yml`.
8. Do not select Docker Stack/Swarm mode.

## 3. Add environment variables

Paste these in the Dokploy Environment editor and replace all secrets:

```env
DOMAIN=erp.example.com
APP_NAME=Universal ERP SaaS
POSTGRES_DB=universal_erp
POSTGRES_USER=erp_user
POSTGRES_PASSWORD=REPLACE_WITH_A_LONG_RANDOM_PASSWORD
REDIS_PASSWORD=REPLACE_WITH_A_LONG_RANDOM_PASSWORD
JWT_SECRET=REPLACE_WITH_AT_LEAST_64_RANDOM_CHARACTERS
ACCESS_TOKEN_MINUTES=30
REFRESH_TOKEN_HOURS=720
ENABLE_BOOTSTRAP=true
BOOTSTRAP_TENANT_NAME=Your Company Name
BOOTSTRAP_TENANT_SLUG=your-company
BOOTSTRAP_ADMIN_NAME=System Administrator
BOOTSTRAP_ADMIN_EMAIL=admin@example.com
BOOTSTRAP_ADMIN_PASSWORD=REPLACE_WITH_A_STRONG_ADMIN_PASSWORD
```

The variables are explicitly referenced by the Compose file and are therefore passed to the correct containers.

## 4. Configure the domain

After the first successful build:

1. Open the Compose application's **Domains** tab.
2. Add domain: `erp.example.com`.
3. Service: `frontend`.
4. Container port: `3000`.
5. Path: `/`.
6. Enable HTTPS.
7. Select Let's Encrypt.

Point the domain's DNS A record to the Dokploy server IP before enabling the certificate.

The API remains private inside the Compose network. The Next.js frontend proxies authenticated requests to `http://api:8080`.

## 5. Deploy and verify

Deploy and check that these services become healthy:

- postgres
- redis
- api
- frontend

Open:

```
https://erp.example.com
```

Check API health from the API container terminal:

```bash
wget -qO- http://api:8080/health
```

## 6. Disable bootstrap after first login

After confirming the administrator account:

1. Change `ENABLE_BOOTSTRAP=false` in Dokploy environment variables.
2. Redeploy.

This prevents re-running bootstrap behavior on future deployments.

## 7. Backups

Both PostgreSQL and Redis use Docker named volumes. Configure Dokploy volume backups for:

- `postgres_data`
- `redis_data`

Database dumps should also be scheduled separately for point-in-time operational recovery.

## Common problems

### Build context not found
Ensure the Compose path is exactly `docker-compose.dokploy.yml` at repository root and the full `backend` and `frontend` directories are committed.

### Domain shows 502/Bad Gateway
Ensure the domain targets service `frontend` and container port `3000`. Do not target port 80 and do not deploy Caddy/Nginx in the Dokploy Compose file.

### Login cookies do not work
Confirm `DOMAIN` is the exact public host and HTTPS is enabled. `COOKIE_SECURE` is already set to `true`.

### Database data disappears
Do not delete volumes when redeploying or deleting the Compose application. Confirm named volumes exist before destructive actions.
