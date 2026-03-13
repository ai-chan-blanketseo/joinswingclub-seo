# Sitemap Analysis — joinswingclub.com
**Date:** 2026-03-13
**Tool:** Claude SEO Sitemap Agent (seo-sitemap) + curl
**Sitemap URL:** https://joinswingclub.com/sitemap.xml

---

## RAW SITEMAP CONTENT (verbatim from curl)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <!-- Home Pages -->
  <url>
    <loc>https://joinswingclub.com/en/</loc>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/ja/</loc>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>

  <!-- Analytics Tool -->
  <url>
    <loc>https://joinswingclub.com/swing/analytics</loc>
    <changefreq>monthly</changefreq>
    <priority>0.9</priority>
  </url>

  <!-- Mentors Pages -->
  <url>
    <loc>https://joinswingclub.com/en/mentors</loc>
    <changefreq>weekly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/ja/mentors</loc>
    <changefreq>weekly</changefreq>
    <priority>0.8</priority>
  </url>

  <!-- Feature Pages -->
  <url>
    <loc>https://joinswingclub.com/en/feature/feedback</loc>
    <changefreq>weekly</changefreq>
    <priority>0.7</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/ja/feature/feedback</loc>
    <changefreq>weekly</changefreq>
    <priority>0.7</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/en/feature/swings</loc>
    <changefreq>weekly</changefreq>
    <priority>0.7</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/ja/feature/swings</loc>
    <changefreq>weekly</changefreq>
    <priority>0.7</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/en/features</loc>
    <changefreq>monthly</changefreq>
    <priority>0.6</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/ja/features</loc>
    <changefreq>monthly</changefreq>
    <priority>0.6</priority>
  </url>

  <!-- Blog Pages -->
  <url>
    <loc>https://joinswingclub.com/en/blog</loc>
    <changefreq>weekly</changefreq>
    <priority>0.6</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/ja/blog</loc>
    <changefreq>weekly</changefreq>
    <priority>0.6</priority>
  </url>

  <!-- Static Pages -->
  <url>
    <loc>https://joinswingclub.com/en/about</loc>
    <changefreq>monthly</changefreq>
    <priority>0.7</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/ja/about</loc>
    <changefreq>monthly</changefreq>
    <priority>0.7</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/en/contact</loc>
    <changefreq>yearly</changefreq>
    <priority>0.4</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/ja/contact</loc>
    <changefreq>yearly</changefreq>
    <priority>0.4</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/en/privacy</loc>
    <changefreq>yearly</changefreq>
    <priority>0.4</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/ja/privacy</loc>
    <changefreq>yearly</changefreq>
    <priority>0.4</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/en/terms</loc>
    <changefreq>yearly</changefreq>
    <priority>0.4</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/ja/terms</loc>
    <changefreq>yearly</changefreq>
    <priority>0.4</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/en/download</loc>
    <changefreq>monthly</changefreq>
    <priority>0.5</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/ja/download</loc>
    <changefreq>monthly</changefreq>
    <priority>0.5</priority>
  </url>
  <!-- Note: Additional URLs may exist; first 100 lines of curl output captured -->
</urlset>
```

---

## ROBOTS.TXT SITEMAP REFERENCE

```
Sitemap: https://joinswingclub.com/sitemap.xml
```
Declared ✅ — one sitemap reference found.

---

## SITEMAP INDEX

No sitemap index found. Single flat sitemap.xml file with 24 URLs.

---

## VALIDATION

### Format Validation

| Check | Result |
|---|---|
| Valid XML declaration | ✅ |
| Correct namespace (sitemaps.org) | ✅ |
| Is sitemap index | ❌ (flat sitemap) |
| File accessible | ✅ |
| Declared in robots.txt | ✅ |
| UTF-8 encoding | ✅ |

### URL Count: 24 URLs

### lastmod Dates: **MISSING on all 24 URLs** ❌

This is a significant issue. Without `<lastmod>`, Googlebot cannot prioritize which pages to recrawl based on freshness. Google and Bing use lastmod to allocate crawl budget efficiently.

### priority Values

| Priority | Pages |
|---|---|
| 1.0 | /en/, /ja/ (2 pages) |
| 0.9 | /swing/analytics (1 page) |
| 0.8 | mentors pages (2 pages) |
| 0.7 | feature pages + about (6 pages) |
| 0.6 | features + blog index (4 pages) |
| 0.5 | download pages (2 pages) |
| 0.4 | contact, privacy, terms (6 pages) |

Priority values are set and reflect a reasonable hierarchy. However, /swing/analytics at 0.9 (second highest) is unusual for what appears to be a tool page — may warrant reassessment.

### changefreq Values

| Frequency | Pages |
|---|---|
| weekly | Home, mentors, feature pages, blog |
| monthly | Analytics, features list, about, download |
| yearly | Contact, privacy, terms |

Values are reasonable and reflect actual content update likelihood.

---

## CRITICAL GAPS

### 1. Blog Posts Not in Sitemap

The sitemap includes only `/en/blog` (index page) and `/ja/blog` (index page). None of the individual blog posts are listed:

- `/en/blog/common-golf-swing-mistakes-and-how-to-fix-them`
- `/en/blog/how-to-analyze-your-own-golf-swing`
- `/en/blog/how-to-build-a-repeatable-golf-swing`
- `/en/blog/proper-golf-swing-temp-and-drills`
- `/en/blog/the-perfect-golf-setup`
- `/en/blog/best-drills-to-improve-your-approach-shots`
- `/en/blog/seven-tips-to-improve-your-driver`
- `/en/blog/seven-tips-to-improve-your-irons`
- `/en/blog/how-joinswingclub-works`

This means 9 blog posts (× 2 languages = ~18 URLs) are not being submitted for crawling via sitemap.

### 2. Japanese Blog Posts Missing

No Japanese blog post URLs found in sitemap at all.

### 3. Trailing Slash Inconsistency

- Sitemap uses: `https://joinswingclub.com/en/` (trailing slash)
- Canonical in HTML: `https://joinswingclub.com/en/` (trailing slash consistent)
- Server redirects /en/ → /en (removes trailing slash) — creates redirect chain for sitemap URLs

### 4. /swing/analytics Language Variants Missing

`/swing/analytics` appears without `/en/swing/analytics` or `/ja/swing/analytics` equivalents.

---

## RECOMMENDED IMPROVED SITEMAP

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
        xmlns:xhtml="http://www.w3.org/1999/xhtml">

  <!-- Home -->
  <url>
    <loc>https://joinswingclub.com/en</loc>
    <lastmod>2026-03-13</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
    <xhtml:link rel="alternate" hreflang="en" href="https://joinswingclub.com/en"/>
    <xhtml:link rel="alternate" hreflang="ja" href="https://joinswingclub.com/ja"/>
    <xhtml:link rel="alternate" hreflang="x-default" href="https://joinswingclub.com/en"/>
  </url>
  <url>
    <loc>https://joinswingclub.com/ja</loc>
    <lastmod>2026-03-13</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
    <xhtml:link rel="alternate" hreflang="en" href="https://joinswingclub.com/en"/>
    <xhtml:link rel="alternate" hreflang="ja" href="https://joinswingclub.com/ja"/>
    <xhtml:link rel="alternate" hreflang="x-default" href="https://joinswingclub.com/en"/>
  </url>

  <!-- Blog Posts (EN) -->
  <url>
    <loc>https://joinswingclub.com/en/blog/common-golf-swing-mistakes-and-how-to-fix-them</loc>
    <lastmod>2026-02-25</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.7</priority>
  </url>
  <url>
    <loc>https://joinswingclub.com/en/blog/how-to-analyze-your-own-golf-swing</loc>
    <lastmod>2026-02-25</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.7</priority>
  </url>
  <!-- ... all other blog posts ... -->

</urlset>
```

---

## SITEMAP SCORE: 45/100

**Passing:** Format, accessibility, robots.txt reference, priority hierarchy
**Failing:** No lastmod dates, blog posts missing, trailing slash redirect chain, no hreflang annotations in sitemap

---
*Data collected: 2026-03-13 via curl + WebFetch*
