# WP-CLI

All Metamanager operations are available as WP-CLI commands under the `wp metamanager` namespace.

---

## Media Commands

| Command | Description |
|---------|-------------|
| `wp metamanager compress --all` | Queue compression jobs for all uncompressed attachments |
| `wp metamanager compress --post-id=<id>` | Queue compression for a specific attachment |
| `wp metamanager embed --all` | Queue metadata write-back for all attachments |
| `wp metamanager embed --post-id=<id>` | Queue metadata write-back for a specific attachment |
| `wp metamanager import --post-id=<id>` | Re-read file metadata and sync to WordPress fields |
| `wp metamanager queue list` | List pending jobs in the queue |
| `wp metamanager queue clear` | Clear all pending jobs |
| `wp metamanager scan` | Scan all attachments and report metadata status |
| `wp metamanager stats` | Show compression savings, job counts, and daemon status |

---

## Metadata Commands

| Command | Description |
|---------|-------------|
| `wp metamanager metadata flush-cache` | Flush cached sitemap transients |
| `wp metamanager metadata ping-sitemap` | Send sitemap ping to search engines |
| `wp metamanager metadata check-links` | Queue a full link check pass |
| `wp metamanager metadata import-settings <file>` | Import settings from a JSON export |
| `wp metamanager metadata export-settings` | Export all settings to JSON |

---

## Examples

```bash
# Compress all uncompressed images
wp metamanager compress --all

# Compress a specific attachment
wp metamanager compress --post-id=123

# Re-read metadata from a file
wp metamanager import --post-id=456

# Check daemon status
wp metamanager stats

# Export settings for backup
wp metamanager metadata export-settings > settings-backup.json

# Import settings on a new site
wp metamanager metadata import-settings settings-backup.json
```
