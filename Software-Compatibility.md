# Software Compatibility & Caveats

Metamanager interacts with the WordPress Media Library and file system. Other plugins and software that also modify media files can cause conflicts. This page documents known interactions by software category.

---

## Image Compression Plugins

**Categories:** ShortPixel, Imagify, EWWW Image Optimizer, TinyPNG (plugin), Kraken, reSmush.it, OptiMole

**Risk level:** Low-Medium

Running multiple compression plugins on the same file concurrently can cause corruption. However:
- Lossless tools are idempotent — running twice produces the same result
- Metamanager checks file size before replacing, so it won't enlarge an already-compressed file
- The per-file `flock` prevents Metamanager daemon-to-daemon conflicts, but does **not** prevent conflicts with external tools

**Recommendation:** Disable other image compression plugins while Metamanager is active. If you need both, process one at a time.

---

## Image Optimization / WebP Generation

**Categories:** ShortPixel, Imagify, EWWW (WebP mode), LiteSpeed Cache image optimization

**Risk level:** Low-Medium

Some plugins generate WebP versions of images or apply their own compression. If both Metamanager and such a plugin process the same file, the result is wasteful but not destructive (lossless compression is idempotent).

**Recommendation:** Choose one compression pipeline. Metamanager handles lossless compression and metadata in a single pass — running a second tool adds processing time without significant benefit.

---

## CDN / Offload Plugins

**Categories:** WP Offload Media, Cloudinary, Bunny CDN, Amazon S3 and CloudFront

**Risk level:** Low-Medium

CDN offload plugins copy files to cloud storage after upload. If they modify files locally or intercept file reads, they can conflict with daemon processing.

**Recommendation:** Process all metadata and compression before activating CDN offload. If both are active, ensure the offload plugin reads files after daemon processing completes.

---

## Caching Plugins

**Categories:** WP Super Cache, W3 Total Cache, LiteSpeed Cache, WP Rocket

**Risk level:** Low

Page cache and object cache plugins do not touch media files. They are safe to use alongside Metamanager.

**Exception:** LiteSpeed Cache's image optimization feature can conflict if compressing the same files. Disable LiteSpeed image optimization when using Metamanager.

---

## Backup Plugins

**Categories:** UpdraftPlus, BackupBuddy, BlogVault, any backup plugin

**Risk level:** Low

Backup plugins typically read files without modifying them. They are safe to use alongside Metamanager.

**Exception:** If a backup plugin performs real-time file watching and the daemon modifies a file during the backup read window, the backup could capture a partially-modified file. This is rare and the inconsistency window is very small.

---

## Media Library Plugins

**Categories:** Real Media Library, FileBird, Media Library Assistant, FluentCRM

**Risk level:** Low

These plugins organize or extend the Media Library but do not modify file contents. They are safe to use alongside Metamanager.

---

## Multisite Considerations

- All sites share the same job queue directory
- All sites share the same OS daemons
- High upload volume on one site can delay processing on other sites
- The **Max batch size** setting is global (applies to all sites)

**Recommendation:** On multisite with high traffic, increase PHP memory limit and the batch size setting.

---

## Memory & Batch Processing

Metamanager checks available memory before each batch processing cycle (cron tick, admin scan, WP-CLI batch). The behavior:

1. **Memory available:** Process up to the configured batch size
2. **Memory limited:** Automatically reduce batch size to fit available memory
3. **Memory critical (<128 MB free):** Pause processing, show admin notice, retry on next cycle

The notice is dynamic — it appears only when a cycle actually hits the memory limit and disappears when memory becomes available.

**Configurable:** Settings → Memory & Batch Processing → Max batch size (10–500, default 50).

---

## Disk Space Requirements

- Video remux creates a temporary copy before atomic swap (2x disk space)
- ExifTool metadata writes require space for the modified file
- The job queue directory accumulates `.json` files during bulk operations

**Recommendation:** Maintain at least 20% free disk space on the WordPress uploads partition.
