# Implementation requirements

For each module inspect existing code, implement missing functionality, and validate representative routes and admin persistence. Mandatory unless inapplicable; optional features require approval.

## URLs
Short meaningful readable unique slugs per content type; editable in admin with automatic suggestions. On published slug change create 301, update internal links and sitemap, avoid chains and loops. Test collisions and old/new URLs.

## Metadata
Editable independent SEO title, description, index/noindex, follow/nofollow, canonical, Open Graph title/description/image; approximate search preview and character counts. Dynamic templates per content type with individual overrides. Escape output; ensure one consistent set of tags. Optional content analysis with target keyword, headings, images and links; scores are advisory.
## AI discovery
Real author/expertise, publisher, language, publication/modification dates, entity data and snippet controls. Distinguish AI search crawlers from training crawlers in robots settings. Optional experimental llms.txt; no promise of AI citations.
## Structured data
Dynamic JSON-LD by content type; admin enable/disable/edit and custom JSON-LD with validation. Organization, LocalBusiness, Article, BreadcrumbList, VideoObject, Product, Offer/AggregateOffer, ProductGroup, shipping and returns where applicable. Real ratings only; valid currency codes and actual price/stock. Link entities; avoid duplicates and fabricated facts. If competitor URLs supplied, compare applicable schema gaps without copying false data. Validate syntax and rich-result eligibility separately.
## Sitemap
Dynamic sitemap_index.xml and separate maps for products, posts, categories, pages and custom types. Accurate lastmod, image entries and human-readable XSL with image counts; configurable pagination and exclusions. Exclude noindex, redirects, deleted and noncanonical URLs. Cache and invalidate on changes.
## Robots
Editable robots.txt with sitemap absolute URL, crawler-specific controls, validation, reset and warnings for global blocks. Do not block crawling of URLs that must expose noindex.
## Canonical
Self canonical by default on indexable pages; manual override; normalize tracking parameters; avoid conflicting tags and invalid targets. Do not blindly canonicalize pagination or distinct content to root. No separate advanced filter/pagination module unless requested.
## Rendering
Use SSR/SSG or equivalent appropriate to stack; primary content, metadata and important schema in initial HTML. Product name, price, stock, description and links; news article, author and date; corporate services and business information. Crawlable anchors with href; infinite scroll needs crawlable discovery paths. Compare initial and rendered HTML.
## HTML
Exactly one meaningful H1 per public page as project convention; editable independently of SEO title. Logical H2–H6; no headings for decorative header/footer/sidebar elements. Semantic main/article/nav/header/footer; editor heading selection, optional table of contents and heading diagnostics. Preserve design.
## Images
Responsive sizes matching rendered slot and device pixel ratio, srcset/sizes, width/height, WebP/AVIF where appropriate, compression, meaningful filenames. Target <=300 KB, project ceiling 400 KB for served variants; report necessary exceptions, not a Google rule. Editable contextual alt in page language, decorative alt="", optional title and AI-assisted alt suggestions. Lazy load below fold, prioritize LCP image. Ensure public content images have crawlable stable URLs and image sitemap entries; no unnecessary attachment pages. Report missing alt and oversized assets.
## Performance
Chrome Lighthouse and Google PageSpeed Insights Performance 90–100 on mobile AND desktop for representative homepage, product, category, article and other public templates. Record URLs, conditions and before/after results; repeat tests, report unavailable external tests, never invent scores. Field CWV targets at 75th percentile: LCP <=2.5s, INP <=200ms, CLS <=0.1. Optimize fonts, CSS/JS, bundles, API payloads, database queries, N+1 and indexes. Use server/frontend/browser caches with safe keys, TTL and invalidation; never leak private data or serve incorrect price/stock. Preserve functionality; retest after changes.
## Links
Mandatory dynamic breadcrumbs with meaningful anchors and BreadcrumbList. Admin per-page report of contextual internal/external links, destination, anchor, status, incoming/outgoing counts. Detect broken internal links and orphan pages. Optional sitewide interactive graph with content-type filters and contextual edges; no automatic link insertion by default.
## Errors and redirects
Custom 404 page returning actual HTTP 404; report missing URLs, hit counts, last hit and referrer when available, with privacy-conscious retention. Admin 301/302 management; prevent chains/loops. Do not redirect all missing pages to homepage; SEO specialist decides. Acceptance: no broken internal links in crawled public scope.
## Google integrations and launch
Admin Search Console verification via meta tag or HTML file; GA4/GTM configuration without code edits, avoid duplicate tracking and protect credentials. Optional authorized Search Console API for reports, URL inspection and sitemap submission. Ordinary products/articles/categories cannot use Google's restricted Indexing API; update sitemap/lastmod on changes and offer manual indexing request guidance. Global index toggle with confirmation and cache invalidation; new/staging sites default noindex until explicit launch approval, preserve existing live settings. Verify effective robots directives and sitemap after toggle. Use access controls for private staging; noindex is not security.
## Scope exclusions
No standalone hreflang, international SEO, PDF SEO, WCAG, advanced faceted navigation or final handover checklist modules. Retain module-specific tests. No unapproved deployment or external integrations. Report unresolved constraints and actual results.
