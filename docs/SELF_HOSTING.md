# Self-hosting Ink

This guide covers a single-instance Ink 1.0 deployment with accounts, devices, AI assistance and manual printing. Operators build the web application and Go API from source; a production container image is not required. Plugin installation, execution and plugin schedules are unavailable in 1.0. Existing plugin database rows, stored workspace fields and installation files are preserved.

Use the default lightweight setup for ordinary self-hosting: the API and PostgreSQL
need no monitoring services. JSON request logs, request IDs, and health checks are
always available. Leave `METRICS_ADDR` and the OTLP endpoint settings empty to keep
metrics collection, database backlog sampling, and trace export disabled. The
[monitoring stack](MONITORING.md) is an optional operations package; you do not
need to start its four or eight services or set a Grafana password to run Ink.

## Requirements

- Node.js 22
- pnpm 10
- Go 1.26.12 (see `server/go.mod`)
- PostgreSQL 16
- A Memobird Open Platform access key for physical printing
- HTTPS and a reverse proxy for any deployment exposed beyond localhost

## Local development

Install the root Git hooks and frontend dependencies:

```bash
pnpm install
pnpm --dir web install
```

Start the API stack and web development server in separate terminals:

```bash
make dev-api
make dev-web
```

The API bootstrap performs these steps:

1. creates `server/.env` from `server/.env.example` when missing;
2. starts the PostgreSQL 16 development container;
3. applies all migrations;
4. creates the local `admin` account when missing;
5. stores its generated password in `server/.dev-admin-password`;
6. starts the API on port `8080`.

Vite serves the web application on `http://localhost:5173` and proxies `/api` to the API.

Do not commit `.env`, `.dev-admin-password`, access keys, device identifiers, or database backups.

## Production configuration

Copy the environment template and replace every placeholder secret:

```bash
cp server/.env.example server/.env
```

The minimum production settings are:

```dotenv
APP_NAME=ink
PORT=8080
DATABASE_URL=postgres://ink:change-me@postgres:5432/ink?sslmode=require
JWT_SECRET=generate-a-long-random-secret
AI_CONFIG_ENCRYPTION_KEY=generate-a-32-byte-random-secret
MEMOBIRD_ACCESS_KEY=your-open-platform-access-key
WORKERS_ENABLED=true
```

Important settings:

| Variable                            | Purpose                                                                                                                                                   |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DATABASE_URL`                      | PostgreSQL connection string. Use TLS outside a private local network.                                                                                    |
| `JWT_SECRET`                        | Signs access tokens. Rotating it invalidates existing access tokens.                                                                                      |
| `AI_CONFIG_ENCRYPTION_KEY`          | Encrypts stored AI keys and plugin binding secrets. Back it up securely.                                                                                  |
| `MEMOBIRD_ACCESS_KEY`               | Enables Memobird device binding and physical printing.                                                                                                    |
| `MEMOBIRD_BASE_URL`                 | Optional provider endpoint override; leave empty for the SDK default.                                                                                     |
| `WORKERS_ENABLED`                   | Enables automatic print-status checks (default `true`). Set `false` during isolated recovery inspections; manual API actions remain enabled.              |
| `PRINT_STATUS_SYNC_ENABLED`         | Enables background completion checks when workers are enabled (default `true`).                                                                           |
| `PRINT_STATUS_POLL_INTERVAL`        | Interval for scanning due print jobs (default `2s`). Healthy jobs are rescheduled after `10s`; bounded batches, leases, and load can delay actual checks. |
| `PRINT_STATUS_BATCH_SIZE`           | Maximum jobs considered per synchronization round (default `20`, maximum `100`).                                                                          |
| `PRINT_STATUS_TIMEOUT`              | Timeout for each provider status request (default `5s`), independent of print submission timeout.                                                         |
| `PRINT_STATUS_RECHECK_INTERVAL`     | Delay after a successful not-printed response (default `10s`); the delay backs off exponentially.                                                         |
| `PRINT_STATUS_MAX_RECHECK_INTERVAL` | Maximum recheck delay (default `5m`); accepted jobs remain queued until completion is confirmed.                                                          |
| `PRINT_STATUS_MAX_ATTEMPTS`         | Number of unsuccessful status checks before the job is marked failed with a check-device message (default `6`); it is never automatically resubmitted.    |
| `TRUSTED_PROXY_CIDRS`               | CIDRs of reverse proxies allowed to supply the configured client-IP header.                                                                               |
| `TRUSTED_PROXY_HEADER`              | Either `forwarded` or `x-forwarded-for`; configure it together with trusted CIDRs.                                                                        |

Review every variable in [`server/.env.example`](../server/.env.example) before deployment.

## Build and run

Build the frontend and API:

```bash
mkdir -p bin
pnpm --dir web install --frozen-lockfile
pnpm --dir web build
go build -C server -o ../bin/ink-api ./cmd/api
go build -C server -o ../bin/ink-migrate ./cmd/migrate
go build -C server -o ../bin/ink-seed ./cmd/seed
```

Apply migrations before starting a new API release:

```bash
cd server
../bin/ink-migrate up
../bin/ink-api
```

The migration command uses a database advisory lock to serialize upgrades and
checks the SHA-256 of each applied SQL file before running new migrations. An
edited or missing recorded file stops the upgrade. Never edit a released
migration; add a new forward migration instead.

Older databases have no stored checksums. Their first upgrade records a baseline
from the current checkout without replaying applied SQL. This cannot establish
whether those files were modified in the past. Before that first upgrade, back
up the database and verify the migration files against the trusted original
release. Keep the recorded baseline and use the same immutable source files for
later upgrades and recovery.

The print-status migration adds persisted check times and pagination indexes,
and schedules previously queued provider jobs for background reconciliation.
Deploy the frontend and API from the same revision because print lists now
return summaries; full content is fetched from the job detail endpoint.
Completion checks run without an open browser. Status workers use recoverable
database leases across API processes. Each started check gets its full timeout;
the worker yields between checks after its 15 s batch budget.

Serve `web/dist/` as static files and proxy `/api/` to `127.0.0.1:8080`. The API does not serve frontend assets itself.

Configure the reverse proxy to compress JavaScript and CSS responses (Brotli when
available). Leave already compressed WOFF2 fonts uncompressed.
Use long-lived immutable caching for hashed files under `web/dist/assets/`,
while keeping `index.html`, `site.webmanifest`, and `sw.js` revalidatable. The
service worker caches only the shell and same-origin static assets; it never
caches API responses.

## Reverse proxy

Terminate TLS at the reverse proxy. Forward `/api/` without stripping the `/api` prefix, and serve the SPA with an `index.html` fallback for client-side routes.

Persistent browser sessions coordinate refresh-token rotation through Web Locks,
which requires a secure browser context (HTTPS or localhost). Tabs reuse only a
rotated session belonging to the same account. Temporary refresh failures retain
the saved session for a later retry.

Ink ignores forwarded client-IP headers by default. If the proxy controls and sanitizes one header family, configure both settings:

```dotenv
TRUSTED_PROXY_CIDRS=127.0.0.1/32,10.0.0.0/8
TRUSTED_PROXY_HEADER=x-forwarded-for
```

Never trust a CIDR that includes arbitrary clients. Login throttling is process-local; multi-instance deployments need a gateway-level or shared global rate limit.

## First login and printer binding

For development, read the generated credentials from `server/.dev-admin-password`. Production operators should create and manage credentials through a controlled bootstrap process rather than preserving the development password file.

The current first-admin bootstrap command is:

```bash
cd server
../bin/ink-seed dev
```

It creates the `admin` account only when it does not already exist and writes the generated password to `server/.dev-admin-password`. Sign in, change the password immediately, move credentials into your normal secret-management workflow, and remove the generated password file from the deployed host.

After login:

1. open **Devices**;
2. add a printer name and the Memobird device identifier;
3. confirm the binding reports `connected`;
4. create a manual print;
5. use **Print preview** before creating or submitting the job.

Preview generation does not contact Memobird. It returns a PNG rendered by the same 384px-wide image pipeline used for physical prints.

## Persistent data and backups

Back up both:

- PostgreSQL, which stores accounts, sessions, workspace state, AI configuration, bindings, print jobs and retained legacy plugin data;
- any existing legacy `PLUGIN_ROOT` directory as private archival material. The 1.0 API does not load or execute its contents.

Also retain the encryption key required to decrypt stored AI and plugin secrets. A database backup without its corresponding encryption key is incomplete.

See [Backup and restore verification](BACKUP_RESTORE.md) for the reproducible
PostgreSQL test and its production limits. Workspace synchronization now uses
revision checks: apply migration `010_workspace_revision.sql` before starting
the updated API and deploy the updated frontend alongside it. Older web clients
must reload because unversioned saves return HTTP 428. See [Workspace API](WORKSPACE_API.md).

The repository does not yet provide automated production backup or restore tooling. Define and test your own PostgreSQL backup, restore, retention, and rollback procedures before relying on Ink for important workflows.

## Health and operations

- `GET /healthz` reports process liveness.
- `GET /readyz` checks PostgreSQL and enabled worker lifecycle, and returns 503 during dependency failure or shutdown.
- Structured API logs are written to stdout.
- Database migrations are explicit and should run once before an application rollout.
- A single API process runs print-status synchronization when `WORKERS_ENABLED` and `PRINT_STATUS_SYNC_ENABLED` are true. Legacy plugin fetching, schedule delivery and inbox cleanup never start.

Optional Prometheus metrics are enabled only when `METRICS_ADDR` is set (for
example, `127.0.0.1:9090`). Leaving it empty disables the registry, HTTP/worker/
business/pool metrics, and the 30-second database backlog sampler. Health checks
and request logs continue to work. Keep the unauthenticated metrics listener on
the host or private monitoring network and do not publish it through the public
reverse proxy. The public API has no `/metrics` route.

If you need historical graphs and alerts, opt into the four-service
[monitoring stack](MONITORING.md). Its `logging` and `tracing` profiles add log
search and trace storage separately, for eight services when both are enabled.
OTLP trace export can also be enabled independently of metrics using an existing
Collector. See [Observability](OBSERVABILITY.md) for configuration, log fields,
and worker-progress limitations.

## Upgrade checklist

1. Back up PostgreSQL, its matching encryption key, deployment configuration and any retained legacy plugin directory.
2. Read the release notes and migration changes.
3. Build the new frontend and API.
4. Run migrations once.
5. Restart the API and publish the new frontend assets.
6. Verify `/healthz`, `/readyz`, login, printer and job listing, workspace reads, and PNG preview generation.

For restoration checks, use `WORKERS_ENABLED=false`, an empty Memobird access key, disabled telemetry and outbound network isolation. Follow [Safe recovery API checks](BACKUP_RESTORE.md#safe-recovery-api-checks) before starting a restored copy.

## Release candidates and version policy

The 1.0 scope is single-instance self-hosting of the core printing and AI workflow.
Plugin routes and execution are removed; their historical tables and files are
retained. This is a documented scope change from 0.x, not a deletion of user data.

Push an existing `vMAJOR.MINOR.PATCH` or prerelease tag such as `v1.0.0-rc.1`. The
release workflow resolves that tag to a commit SHA and runs frontend audit/quality,
Go formatting/tests/build/lint and reachable-vulnerability checks, isolated API
database smoke, and optional monitoring contracts against that SHA. Only successful
candidates produce a draft GitHub Release. Tags must never be moved after creation.

Only the first run triggered by a tag push generates release notes. Retries and
manual runs preserve the draft text. If the first run failed before creating a
draft, write the notes in the new draft before publishing.

Review the draft release notes and include the scope, compatibility/migration
changes, exact checks, and the limits of the recorded acceptance evidence. Re-run
the release workflow manually with its existing tag and `publish=true` to publish.
Tags with a prerelease suffix publish as prereleases. A stable tag additionally
requires `physical_print_verified=true`: a human declaration that real Memobird
binding, manual printing, network recovery and completion status were checked.
This declaration is not an automated device test and must not be selected without
the actual evidence. Automated tests never contact a physical printer.

Once published, 1.x patch/minor releases preserve the documented core `/api/v1`
contracts and retained user data. New schema changes use new forward migrations;
released migration files are immutable. Breaking contracts require a new major
version and explicit migration notes. Deploy the frontend and API from the same
revision. Operators define their production backup frequency, retention and
recovery objectives; a source release does not establish a deployment's RPO/RTO.
See [Security policy](../SECURITY.md) for supported versions.

## Verification

Before deploying a commit:

```bash
make check-web
make check-api
make check-local-ci
```

`make smoke-api` creates an isolated temporary PostgreSQL container, keeps credentials in a private temporary directory, and removes them on exit. It leaves the development database, `.env`, and `.dev-admin-password` unchanged and does not contact the physical printer provider. Docker is required. CI may reuse its own empty disposable database by setting `INK_SMOKE_BOOTSTRAP_DB=0` and an explicit `DATABASE_URL`.

On macOS, local CI exposes the act cache on port `18333` through
`host.docker.internal` so Docker can reach it even when a VPN changes the
automatically selected host address. Keep that port free and run local CI jobs
one at a time. Linux uses act's default cache configuration.
