# SEO

`php scripts/quality/seo_audit.php <base-url>` → **13 / 13 public pages pass**.

- Titles of 60 characters or fewer, descriptions of 150 characters or fewer, canonical URL, Open Graph, and Twitter cards on every page
- Exactly one `<h1>` per page
- JSON-LD: Organization, WebSite, Store, ItemList, CollectionPage, **Product + Offer** (server-rendered per product), FAQPage, ContactPage, BreadcrumbList, PrivacyPolicy, TermsOfService
- Visible breadcrumbs, with internal linking through the shared header and footer
- `sitemap.xml` with 52 URLs, including every product (`php scripts/quality/generate_sitemap.php`)
- `robots.txt` blocks account, checkout, admin, `backend/`, and `pages/`. `llms.txt` and `llms-full.txt` guide AI crawlers
- Clean URLs, with legacy `*.php` URLs returning `301`
- WebP images with `alt` text, immutable 30-day asset caching, gzip/brotli, and async non-critical CSS
