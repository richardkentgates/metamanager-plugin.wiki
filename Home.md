# Metamanager Plugin

**Metamanager** is a WordPress plugin for complete metadata management at both layers of the stack — the files themselves and your web presence.

**Media layer** — lossless compression for images, video, and audio; bidirectional metadata sync between WordPress fields and embedded file tags (EXIF/IPTC/XMP, ID3, QuickTime atoms, Vorbis comments, and XMP); PDF metadata import and write-back; GPS coordinate import; write-back verification — all via OS-level daemons using ExifTool and ffmpeg.

**Web layer** — per-post/page/term/user title and description control; Open Graph and Twitter/X card output for all content types; Schema.org JSON-LD for 20+ types (Article, LocalBusiness, Product, Event, FAQPage, Recipe, and more); XML sitemaps (pages, media, video); HTML sitemap shortcode; robots.txt management; async broken link checker; business profile with contact card block; author profiles with structured data.

[![License: GPL-3.0-or-later](https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![WordPress](https://img.shields.io/badge/WordPress-6.2%2B-21759B?logo=wordpress&logoColor=white)](https://wordpress.org)
[![PHP](https://img.shields.io/badge/PHP-8.0%2B-777BB4?logo=php&logoColor=white)](https://php.net)
[![Platform](https://img.shields.io/badge/Platform-Linux-FCC624?logo=linux&logoColor=black)](https://github.com/richardkentgates/metamanager-plugin#requirements)
[![Multisite](https://img.shields.io/badge/Multisite-compatible-brightgreen)](https://github.com/richardkentgates/metamanager-plugin#multisite)
[![PHPStan](https://img.shields.io/badge/PHPStan-level%205-brightgreen)](https://phpstan.org)

**[Full documentation → metamanager.richardkentgates.com](https://metamanager.richardkentgates.com)**

---

## Wiki Pages

| Page | Contents |
|------|----------|
| [[Installation]] | Requirements, daemon package, plugin install, updating |
| [[Configuration]] | Settings: compression, REST API, upload notifications, uninstall |
| [[Metadata Fields]] | Full tag mapping tables for every supported file type |
| [[Schema and Open Graph]] | JSON-LD output, Open Graph tags, license link |
| [[Media Sitemaps]] | `/sitemap-media.xml` and `/sitemap-video.xml` — settings, field mapping |
| [[RSS Feed]] | Feed cleanup settings — what gets stripped, why, and all options |
| [[WP-CLI]] | All commands with flags and examples |
| [[REST API]] | All endpoints, parameters, authentication, access control |
| [[Uninstall]] | Admin route, daemon removal, manual SQL cleanup |
| [[Credits]] | Open source tools and licenses |
| [[Contributing]] | Local dev setup, running PHPStan, CI jobs, submitting changes |

---

## Links

- [GitHub repository](https://github.com/richardkentgates/metamanager-plugin)
- [Server repository](https://github.com/richardkentgates/metamanager)
- [Plugin documentation](https://metamanager.richardkentgates.com)
- [Server documentation](https://metamanager.richardkentgates.com)
- [Report an issue](https://github.com/richardkentgates/metamanager-plugin/issues)
- [Sponsor](https://github.com/sponsors/richardkentgates)
