# Kubernetes credentials

Create the namespace first. Provision two Secrets there through a secret manager before starting these workloads.

- `getfetch-postgres-auth` needs `POSTGRES_PASSWORD`. Use a unique random password.
- `getfetch-secrets` needs `DATABASE_URL` for the database on `getfetch-postgres:5432`. URL-encode the password. Set `RESEND_API_KEY`, `WEBHOOK_URL` and `NOTIFY_EMAIL` here when used.

Use a dedicated, least-privileged application role for the connection URL. With an existing data volume, rotate the PostgreSQL role password in the database first and coordinate the rollout. Changing just the Kubernetes Secret does not rotate an initialized database. Keep Secret values out of the repository and shell history.
