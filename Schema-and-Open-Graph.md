# Schema and Open Graph

---

## Schema.org JSON-LD

JSON-LD blocks emitted in `wp_head` for 20+ Schema.org types. Every type is configurable via the per-post metadata panel and the site-level business profile.

| Schema type | Source | Key fields |
|-------------|--------|------------|
| `WebSite` | Site settings | name, url, description, SearchAction |
| `Organization` | Business profile | name, url, logo, address, phone, email, sameAs |
| `LocalBusiness` | Business profile | All Organization fields + openingHours, priceRange, geo |
| `Article` | Post editor | headline, description, author, datePublished, dateModified, image |
| `BlogPosting` | Post editor | Same as Article |
| `NewsArticle` | Post editor | Same as Article + dateline |
| `WebPage` | Page editor | name, description, url, breadcrumb |
| `BreadcrumbList` | Automatic | Generated from WordPress hierarchy |
| `Person` (author) | User profile | name, url, sameAs, jobTitle, description |
| `ImageObject` | Media library | name, description, creator, copyright, dateCreated, geo |
| `VideoObject` | Media library | name, description, creator, uploadDate, duration, thumbnailUrl |
| `AudioObject` | Media library | name, description, creator, uploadDate, duration |
| `DigitalDocument` | Media library (PDF) | name, description, author, dateCreated |
| `Product` | Post meta panel | name, description, offers, brand, sku |
| `FAQPage` | Post meta panel | mainEntity (Question/Answer pairs) |
| `HowTo` | Post meta panel | name, description, steps, totalTime |
| `Recipe` | Post meta panel | name, recipeIngredient, recipeInstructions, cookTime |
| `Event` | Post meta panel | name, startDate, endDate, location, offers |
| `Course` | Post meta panel | name, description, provider |
| `JobPosting` | Post meta panel | title, datePosted, validThrough, employmentType |
| `Review` | Post meta panel | reviewRating, author, itemReviewed |
| `Service` | Post meta panel | name, description, provider, areaServed |
| `TouristTrip` | Post meta panel | name, description, itinerary, offers |
| `RealEstateListing` | Post meta panel | name, address, offers, floorSize |

---

## Open Graph

Full Open Graph output for all WordPress content types and all media types.

| Context | Tags emitted |
|---------|--------------|
| Posts & pages | `og:type`, `og:title`, `og:description`, `og:url`, `og:image` |
| Images | `og:type=image`, `og:image`, `og:image:width/height/type/alt` |
| Video attachments | `og:type=video.other`, `og:video`, `og:video:width/height/type` |
| Audio attachments | `og:type=music.song`, `og:audio`, `og:audio:type` |
| Articles | `article:published_time`, `article:modified_time`, `article:author` |
| Site-wide | `og:site_name`, `og:locale` |

---

## Twitter / X Card

Alongside Open Graph, Metamanager emits `twitter:card` (summary or summary_large_image), `twitter:title`, `twitter:description`, `twitter:image`, and `twitter:creator` (from the post author's Twitter profile field).
