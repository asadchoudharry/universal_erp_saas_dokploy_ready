# Security and Compliance Plan

Implemented controls:

- Bcrypt password hashing
- Short-lived JWT access tokens
- Rotating refresh tokens stored as hashes
- RBAC permission middleware
- Tenant isolation in business queries
- Audit logging
- CORS allow-list
- Reverse-proxy rate limiting and security headers
- Non-root containers
- Secrets through `.env`, not source code

Before public production:

- Enable HTTPS using a domain and trusted certificate
- Replace all default credentials
- Put the VPS firewall on ports 22, 80 and 443 only
- Use SSH keys and disable password SSH login
- Schedule encrypted off-site backups
- Add vulnerability scanning and dependency update automation
- Add privacy policy, retention rules, data export and deletion procedures for GDPR-style requirements
- Conduct an independent penetration test before onboarding sensitive clients

SOC 2 and GDPR are organizational compliance programs, not a checkbox created by code alone. This architecture supports the required logging, access control, retention and incident-response processes.

## Browser session security

The browser does not store access or refresh tokens in `localStorage`. The Next.js backend-for-frontend exchanges credentials with the Go API and stores tokens in HttpOnly, SameSite cookies. HTTPS deployment marks them Secure. Write requests sent through the BFF are checked against the request origin, tokens are refreshed server-side, and failed sessions are cleared. Direct third-party API clients may still use bearer tokens against `/api/v1`.
