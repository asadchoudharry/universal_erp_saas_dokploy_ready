# Codex Task 01 — Validate and Run

Read `AGENTS.md`, `README.md` and all files in `docs/`.

1. Run `gofmt -w ./cmd ./internal ./migrations` inside `backend`.
2. Run `go mod tidy` and `go test ./...`.
3. Run `npm install` and `npm run build` inside `frontend`.
4. Run `docker compose config` and `docker compose up --build`.
5. Verify `/health`, login, dashboard and tenant-isolation behavior.
6. Fix only verified errors; do not weaken security or remove tenant filters.
7. Record every fix in `docs/CHANGELOG.md`.
