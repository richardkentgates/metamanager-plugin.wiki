# Configuration

Settings are at **Metamanager → Settings**. The page is divided into several sections.

---

## Titles & Descriptions

| Setting | Description |
|---------|-------------|
| **Default title template** | Template used when no per-post override is set. Tokens: `%%post_title%%`, `%%sitetitle%%`, `%%sep%%`, `%%search_query%%`, `%%author_name%%`, `%%current_year%%` |
| **Separator character** | Character used between title parts (e.g. `|`, `-`, `·`) |
| **Meta description fallback** | Source for auto-generated descriptions: excerpt, first paragraph, or none |

---

## Social

| Setting | Description |
|---------|-------------|
| **Default OG image** | Fallback image for Open Graph when no featured image is set |
| **Twitter/X card type** | `summary` or `summary_large_image` |
| **Facebook App ID** | Optional Facebook App ID for analytics |
| **Social profile URLs** | Additional social profile links for `sameAs` schema output |

---

## Schema

| Setting | Description |
|---------|-------------|
| **Site-wide schema type** | Default schema type for the site (`Organization` or `LocalBusiness`) |
| **Output per post type** | Enable/disable Schema.org JSON-LD per post type |
| **Breadcrumb style** | Breadcrumb output style |

---

## Sitemaps

| Setting | Default | Description |
|---------|---------|-------------|
| **Serve media sitemap** | On | Enable `/sitemap-media.xml` |
| **Include image nodes** | On | Toggle `<image:image>` extension nodes |
| **Serve video sitemap** | On | Enable `/sitemap-video.xml` |
| **YouTube embeds** | On | Include YouTube embeds in video sitemap |
| **Vimeo embeds** | On | Include Vimeo embeds in video sitemap |
| **Self-hosted video** | On | Include `<video src="…">` tags |
| **Ping on publish** | On | Send sitemap ping to Google/Bing on publish |

---

## Robots

| Setting | Description |
|---------|-------------|
| **Per-post-type noindex** | Default noindex for selected post types |
| **Global robots.txt additions** | Custom directives appended to robots.txt |

---

## Links

| Setting | Description |
|---------|-------------|
| **Check interval** | Hours between link check passes |
| **Request timeout** | Timeout for HTTP requests in seconds |
| **Email alerts** | Enable/disable email alerts for broken links |
| **Alert recipient** | Email address for broken link alerts |

---

## REST API

Controls access to all `metamanager/v1` endpoints.

| Setting | Description |
|---------|-------------|
| **Disable REST API** | When checked, all `/wp-json/metamanager/v1/*` requests receive `403 Forbidden` |
| **Allowed IP addresses** | Comma-separated list of IPs permitted to use the API. Leave blank to allow all. |

---

## Upload Receipts

| Setting | Description |
|---------|-------------|
| **Extra CC address** | Additional address to CC on every upload receipt sent to the admin |

Per-user receipt preferences are controlled from **Users → Your Profile → Metamanager**.

---

## Metadata Embedding

| Setting | Default | Description |
|---------|---------|-------------|
| **Embed site name and URL** | On | Include Publisher and Website fields in write-back jobs |

---

## Uninstall

| Setting | Description |
|---------|-------------|
| **Remove all data on uninstall** | When enabled, deleting the plugin removes all options, post meta, job log table, and queue directory. **Disabled by default.** |
