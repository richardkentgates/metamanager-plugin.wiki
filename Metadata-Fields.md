# Metadata Fields

Metamanager adds a metadata panel to every post, page, custom post type edit screen, term editor, and user profile.

---

## Title & Description

Override the default title and meta description for any individual post, page, or term. Default templates (configurable per post type) are used when no override is set.

**Variable tokens:** `%%post_title%%`, `%%sitetitle%%`, `%%sep%%`, `%%search_query%%`, `%%author_name%%`, `%%current_year%%`, and more.

Dedicated templates are available for search results pages and 404 error pages.

---

## Canonical URL

Set a custom canonical URL on any post or page. Defaults to the WordPress permalink. Useful for content syndication and paginated posts.

---

## Per-post Robots

Set `noindex`, `nofollow`, `noarchive`, or `nosnippet` on individual posts without touching the global robots.txt configuration.

---

## File Metadata Fields

Extended WordPress fields added by Metamanager:

| Field | Description |
|-------|-------------|
| Creator | Image/video creator |
| Copyright | Copyright notice |
| Owner | Image/video owner |
| Headline | Short headline |
| Credit | Credit line |
| Keywords | Comma-separated keywords |
| Date Created | Original creation date |
| Rating | 0–5 stars |
| City | City name |
| State/Province | State or province |
| Country | Country name |
| Publisher | Site name (auto-populated) |
| Website URL | Site URL (auto-populated) |

All fields are registered post meta, accessible via REST, and embedded by the daemon.

---

## File Metadata by Format

| Format | Standards written | Fields |
|--------|-------------------|--------|
| JPEG, PNG, TIFF | EXIF + IPTC + XMP | Title, Description, Creator, Copyright, Source, Keywords, Date Created, Rating, City, State, Country, GPS |
| WebP, GIF | XMP | Title, Description, Creator, Copyright, Keywords |
| MP4, MOV, M4A | QuickTime atoms + XMP | Title, Description, Creator, Copyright, Keywords, Date |
| AVI, WMV, WMA | XMP only | Title, Description, Creator, Copyright, Keywords |
| MKV, WebM, OGV | Read-only | Metadata imported on upload; write-back not supported |
| MP3 | ID3v2 | Title, Artist, Album, Comment, Genre, Year, Track |
| OGG, FLAC | Vorbis comments | Title, Artist, Album, Comment, Genre, Date |
| WAV, WMA | XMP only | Title, Description, Creator, Copyright |
| PDF | PDF metadata + XMP | Title, Author, Keywords, Creation Date |

---

## Bidirectional Sync

- **File → WordPress:** On upload, ExifTool reads embedded tags and pre-populates empty WordPress fields. Existing user values are never overwritten.
- **WordPress → File:** After saving a media item, the daemon reads current WordPress values and writes them back into the file.

---

## GPS & Location

GPS coordinates (latitude, longitude, altitude) embedded by camera hardware are automatically read from EXIF on upload and stored as `_mm_gps_lat`, `_mm_gps_lng`, `_mm_gps_alt`. When present, they are included in `ImageObject` JSON-LD output as a `GeoCoordinates` node.

---

## Write-back Verification

After the daemon successfully writes metadata into a file, Metamanager queues a re-read job to verify the embedded values match what WordPress holds. Discrepancies are recorded in `mm_verify_discrepancies` post meta and shown as an amber warning on the attachment edit screen.
