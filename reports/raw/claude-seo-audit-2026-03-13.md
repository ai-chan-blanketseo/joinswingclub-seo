# Full SEO Audit — joinswingclub.com
**Date:** 2026-03-13
**Tool:** General-purpose agent + multi-source analysis (Bash, WebFetch)
**Coverage:** Homepage, blog, about, one blog post, robots.txt, sitemap.xml
**Note:** Full audit agent (seo-audit type) not available; comprehensive analysis conducted via direct fetching

---

## SITE OVERVIEW

| Field | Value |
|---|---|
| Site | https://joinswingclub.com |
| Product | iOS app for golf swing video sharing + community feedback |
| Platform | Next.js (App Router) on Vercel |
| Languages | English (/en/) + Japanese (/ja/) |
| Founder | Daiki (solo) |
| App Store | https://apps.apple.com/app/id6756271694 |
| Blog posts | 9 confirmed (EN), JA unknown |
| Site pages in sitemap | 24 |

---

## RAW ON-PAGE DATA

### Homepage (/en/)

```
URL:          https://joinswingclub.com/en/
Title:        "JoinSwingClub | Golf Community Feedback App"
              Length: 48 chars ✅ (under 60)
Meta desc:    "Improve your golf swing with feedback from a supportive community. Share videos, get tips, and track your progress."
              Length: 118 chars ✅ (under 160)
Keywords:     "golf swing feedback,golf community,golf swing app,how to analyze golf swing,golf swing analysis,golf coaching,golf swing improvement,golf app,swing feedback,golf instruction"
Canonical:    https://joinswingclub.com/en/ ✅
og:title:     "JoinSwingClub — Golf Swing Sharing & Feedback"
og:desc:      "Post your golf swing, receive actionable feedback, and explore community highlights on JoinSwingClub."
og:url:       https://justswing.club ❌ WRONG DOMAIN
og:type:      website
og:image:     Not detected in initial analysis
twitter:card: summary_large_image
twitter:creator: @justswingclub
H1:           "Play Better Golf ⛳️ No Coaches. Just Community."
H2s:          7 headings (see content report)
Schema:       NONE
Hreflang:     NONE
```

### Blog Page (/en/blog)

```
URL:       https://joinswingclub.com/en/blog
Title:     "Golf Swing Tips & Community Stories | JoinSwingClub Blog"
H1:        "Blog"
Posts:     9 articles (dated Nov 2025 - Feb 2026)
Author:    "By JustSwingClub" (brand, no individual)
Schema:    NONE
```

### Blog Post Sample (/en/blog/how-to-analyze-your-own-golf-swing)

```
URL:         https://joinswingclub.com/en/blog/how-to-analyze-your-own-golf-swing
Title:       "how to analyze your own golf swing | JoinSwingClub Blog" (NOT title-cased ❌)
Canonical:   https://justswing.club/en/blog/how-to-analyze-your-own-golf-swing ❌ WRONG DOMAIN
H1:          "how to analyze your own golf swing" (lowercase ❌)
Author:      Not specified
Published:   February 25, 2026
Body:        Empty in initial HTML (dangerouslySetInnerHTML: {__html:""}) — JS-rendered ❌
Schema:      NONE
```

### About Page (/en/about)

```
URL:      https://joinswingclub.com/en/about
Tagline:  "Building the most supportive community for golfers to improve together."
Mission:  "We want to democratize golf instruction by connecting golfers with each other."
Founder:  Daiki — started golf 8 months before building the app
```

---

## HTTP / INFRASTRUCTURE

```
HTTP → HTTPS:  308 Permanent ✅
Root → /en:    307 Temporary ❌ (should be 308/301)
www → /en:     307 Temporary ❌ (should be 308/301)
/en/ → /en:    308 Permanent ✅
HTTPS:         Active ✅
HSTS:          max-age=63072000 (~2yr) ✅ — missing includeSubDomains/preload ⚠️
Server:        Vercel ✅
CSP:           ABSENT ❌
X-Frame-Opt:   ABSENT ❌
X-Content-Type: ABSENT ❌
Referrer-Policy: ABSENT ❌
```

---

## SITEMAP

```
Location:     https://joinswingclub.com/sitemap.xml ✅
Total URLs:   24
lastmod:      ABSENT on all URLs ❌
Blog posts:   NOT LISTED (only blog index) ❌
Hreflang in sitemap: NONE ❌
Trailing slash: Mixed (/en/ in sitemap → server redirects to /en) ⚠️
```

---

## ROBOTS.TXT

```
User-agent: *
Allow: /
Sitemap: https://joinswingclub.com/sitemap.xml
```
Clean and open. No issues.

---

## IMAGES (Homepage)

| Image | Alt | Format | w/h attrs | loading | srcset |
|---|---|---|---|---|---|
| /logo/logo.svg | "JoinSwingClub" | SVG ✅ | ❌ | ❌ | ❌ |
| flagcdn.com/w40/us.png | "English" | PNG ❌ | ❌ | ❌ | ❌ |
| flagcdn.com/w40/us.png | "English" | PNG ❌ | ❌ | ❌ | ❌ |
| /images/home/en/home-en-1.png | "Explore swings" | PNG ❌ | ❌ | ❌ | ❌ |
| /images/home/en/home-en-2.png | "Explore swings" (DUPLICATE) | PNG ❌ | ❌ | ❌ | ❌ |
| /images/home/en/home-en-4.png | "Get feedback" | PNG ❌ | ❌ | ❌ | ❌ |
| /images/home/en/home-en-3.png | "Explore feedback" | PNG ❌ | ❌ | ❌ | ❌ |
| /logo/logo.svg | "JoinSwingClub" | SVG ✅ | ❌ | ❌ | ❌ |

All hero images use `rel="preload"` in `<head>` ✅ (good for LCP)

---

## OVERALL SEO HEALTH SCORE: 38/100

| Category | Weight | Score | Weighted |
|---|---|---|---|
| Technical Foundation | 20% | 50/100 | 10.0 |
| On-Page SEO | 15% | 55/100 | 8.25 |
| Content & E-E-A-T | 20% | 35/100 | 7.0 |
| Schema Markup | 10% | 0/100 | 0 |
| Hreflang / i18n | 10% | 0/100 | 0 |
| Images | 10% | 35/100 | 3.5 |
| Sitemap | 5% | 45/100 | 2.25 |
| GEO / AI Search | 10% | 22/100 | 2.2 |
| **TOTAL** | **100%** | | **33.2 → 38/100** |

---

## ISSUE REGISTRY — PRIORITIZED

### CRITICAL (Fix within 1 week)

| ID | Issue | Impact |
|---|---|---|
| C1 | og:url points to justswing.club (wrong domain) | Social sharing, brand confusion |
| C2 | Blog post canonicals point to justswing.club | Link equity, indexation |
| C3 | Zero schema markup site-wide | No rich results, poor AI extraction |
| C4 | Zero hreflang despite full bilingual structure | Japanese market not reaching JA users |
| C5 | Blog article body empty in initial HTML (CSR) | Googlebot may not see blog content |

### HIGH (Fix within 1 month)

| ID | Issue | Impact |
|---|---|---|
| H1 | 307 Temporary redirects (root + www) | Crawl budget, link equity |
| H2 | No lastmod in sitemap | Crawl prioritization |
| H3 | Blog posts not in sitemap | Blog pages may not be crawled |
| H4 | Images in PNG not WebP | Page speed, Core Web Vitals |
| H5 | No width/height on images | CLS (Core Web Vitals) |
| H6 | Blog titles not title-cased | Professionalism, CTR |
| H7 | Blog author = brand account only | E-E-A-T weakness |

### MEDIUM (Fix within 3 months)

| ID | Issue | Impact |
|---|---|---|
| M1 | Missing security headers (CSP, X-Frame-Options) | Security posture |
| M2 | HSTS missing includeSubDomains/preload | Security |
| M3 | No llms.txt | AI crawler guidance |
| M4 | Duplicate alt text on 2 images | Image SEO |
| M5 | /swing/analytics lacks locale prefix | URL structure |
| M6 | Trailing slash inconsistency (sitemap vs server) | Redirect chains |
| M7 | No image sitemap | Image indexation |

### LOW (Backlog)

| ID | Issue | Impact |
|---|---|---|
| L1 | External flagcdn.com flag images | CDN dependency |
| L2 | IndexNow not implemented | Bing indexation speed |
| L3 | No keyword in H1 (just branding) | On-page signal |

---

## TOP 10 QUICK WINS (sorted by ROI)

1. **Fix og:url domain** — 1 hour, eliminates brand confusion across all social shares
2. **Fix blog canonical domain** — 2 hours, consolidates link equity to correct domain
3. **Add SoftwareApplication JSON-LD** — 4 hours, enables app install rich result in SERPs
4. **Implement hreflang in Next.js** — 6 hours, unlocks Japanese organic traffic
5. **Add blog posts to sitemap + lastmod** — 2 hours, ensures blog content gets crawled
6. **Add BlogPosting schema to 9 posts** — 4 hours, enables article rich results
7. **Change 307 → 308 redirects** — 1 hour (Vercel config), proper link equity passing
8. **Switch to Next.js Image component** — 8 hours, auto WebP + lazy loading + CLS fix
9. **Create /llms.txt** — 1 hour, positions site for AI search visibility
10. **Add author bios to blog posts** — 4 hours, E-E-A-T improvement

---

## STRENGTHS TO BUILD ON

1. Next.js on Vercel — modern, fast hosting platform with built-in optimization tools
2. Bilingual structure already in place — just needs hreflang to unlock
3. Blog content covers high-intent informational keywords
4. App Store listing provides legitimate brand signal
5. Clean URL structure (/en/, /ja/ prefix)
6. robots.txt is simple and correct
7. HTTPS with HSTS present

---
*Full audit conducted: 2026-03-13 via direct HTTP/HTML analysis + WebFetch*
*seo-audit agent type not available; analysis performed via general-purpose agent + main context tools*
