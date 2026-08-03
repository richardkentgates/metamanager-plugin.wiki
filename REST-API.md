# REST API

All Metamanager REST routes are under `/wp-json/metamanager/v1/`.

---

## Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/jobs` | List recent jobs (paginated). Query params: `status`, `page`, `per_page` | manage_options |
| GET | `/jobs/<id>` | Get a single job by ID | manage_options |
| POST | `/jobs/<id>/retry` | Re-queue a failed job | manage_options |
| GET | `/status` | Daemon health: PID file presence + OS tool detection | manage_options |
| GET | `/attachment/<id>` | Metadata fields for a specific attachment | edit_post |

---

## Authentication

Standard WordPress authentication applies:
- `X-WP-Nonce` header for cookie-based sessions
- Application password for basic auth
- Cookie authentication for logged-in users

Capability checks (`manage_options` or `edit_post`) are enforced on all endpoints.

---

## IP Restriction

From **Settings → REST API**, enter a comma-separated list of allowed IP addresses or CIDR ranges. Requests from unlisted IPs receive a `403` before any capability check runs. Leave blank to allow all.

---

## Disable All Endpoints

A single toggle completely disables all Metamanager REST endpoints. This does not affect WordPress core REST routes.
