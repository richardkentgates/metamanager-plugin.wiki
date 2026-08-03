# RSS Feed

Metamanager cleans up WordPress's default RSS 2.0 feed output via output buffering.

---

## What Gets Stripped

| Element | Reason |
|---------|--------|
| `<wfw:commentRss>` | Comment feed noise — not needed for most feeds |
| `<slash:comments>` | Comment count element — redundant with modern themes |
| `xmlns:wfw` | Well-Formed Web namespace declaration |
| `xmlns:slash` | Slash namespace declaration |
| `<atom:link rel="self">` | Self-referencing atom link |
| Generator tag | WordPress version leak via `the_generator` filter |

---

## Settings

| Setting | Description |
|---------|-------------|
| **Strip RSS noise** | Enable/disable the feed cleanup output buffer |
| **Excerpt vs full content** | Toggle between excerpt and full content in feed items |
| **Custom channel title** | Override the default feed channel title |
| **Custom channel copyright** | Add a copyright notice to the feed channel |

Configured from **Metamanager → RSS Feed**.
