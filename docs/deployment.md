# Deployment

## Local

1. Install Docker Desktop.
2. Clone the repository.
3. Run docker compose up --build.
4. Open http://localhost:3000.
5. Check http://localhost:5000/health.

## Production hardening

Use HTTPS, a managed PostgreSQL service, strong randomly generated secrets, secret management, database backups, image scanning, non-development credentials and a real deployment platform.

## Rollback

Keep immutable image tags/releases. If a deployment fails health checks, stop promotion and redeploy the previous known-good image.