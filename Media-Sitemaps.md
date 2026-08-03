# Media Sitemaps

Three XML sitemap types plus an HTML sitemap shortcode. All XML sitemaps are cached (1-hour transient) and automatically flushed on publish, update, or media upload.

---

## XML Sitemaps

| URL | Contents | Configurable? |
|-----|----------|---------------|
| `/sitemap.xml` | All public posts, pages, and custom post types; all public taxonomies | Enable/disable per post type and taxonomy |
| `/sitemap-media.xml` | All images and videos in the media library with EXIF/metadata-enriched fields | Enable/disable per media type |
| `/sitemap-video.xml` | Google Video Sitemap format for all video attachments with duration, thumbnail, description | On/off toggle |

---

## HTML Sitemap

Use `[mm_sitemap]` shortcode to embed a formatted HTML sitemap on any page.

```
[mm_sitemap post_types="post,page" depth="2"]
```

**Attributes:**
- `post_types` — comma-separated list of post types to include
- `taxonomies` — comma-separated list of taxonomies to include
- `depth` — maximum hierarchy depth

---

## Robots.txt

Active sitemaps are automatically appended as `Sitemap:` directives to `robots.txt` via the `robots_txt` filter. Per-post-type noindex rules disallow crawling of selected types globally. Individual posts can be set noindex from the metadata panel.

---

## Ping on Publish

Google and Bing receive a non-blocking sitemap ping whenever a post is published. Configurable in **Metamanager → Sitemaps**.

---

## Settings

| Setting | Default | Description |
|---------|---------|-------------|
| **Serve media sitemap** | On | Enable `/sitemap-media.xml` |
| **Include image nodes** | On | Toggle `<image:image>` extension nodes |
| **Serve video sitemap** | On | Enable `/sitemap-video.xml` |
| **YouTube embeds** | On | Include YouTube embeds in video sitemap |
| **Vimeo embeds** | On | Include Vimeo embeds in video sitemap |
| **Self-hosted video** | On | Include `<video src="…">` tags |
| **Ping on publish** | On | Send sitemap ping to Google/Bing |
