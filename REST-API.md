# REST API

All Metamanager REST routes are under `/wp-json/metamanager/v1/`.

---

## Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/jobs` | List recent jobs (paginated). Query params: `status`, `page`, `per_page` | edit_others_posts |
| GET | `/jobs/{id}` | Get a single job by DB row ID | edit_others_posts |
| GET | `/attachment/{id}/status` | Compression + sync status for one attachment | upload_files |
| POST | `/attachment/{id}/compress` | Queue compression for one attachment | edit_others_posts |
| POST | `/attachment/{id}/embed` | Queue metadata embedding for one attachment | edit_others_posts |
| POST | `/compression-status` | Batch compression status (Media Library column polling) | upload_files |
| GET | `/stats` | Aggregate compression stats | edit_others_posts |
| GET | `/status` | System status (daemons, queues, tools) | manage_options |
| GET | `/attachment/<id>` | Metadata fields for a specific attachment | edit_post |

---

## Authentication

Standard WordPress authentication applies:
- `X-WP-Nonce` header for cookie-based sessions
- Application password for basic auth
- Cookie authentication for logged-in users

Capability checks are enforced on all endpoints. Write operations require `edit_others_posts`; per-attachment actions require `edit_post` (owner or Editor+); system status requires `manage_options`.

---

## IP Restriction

From **Settings → REST API**, enter a comma-separated list of allowed IP addresses or CIDR ranges. Requests from unlisted IPs receive a `403` before any capability check runs. Leave blank to allow all.

---

## Disable All Endpoints

A single toggle completely disables all Metamanager REST endpoints. This does not affect WordPress core REST routes.
