# Claude SEO Feature Results — joinswingclub.com
**Date:** 2026-03-13
**Site:** https://joinswingclub.com (Golf Swing Community App — iOS, EN+JA)
**Platform:** Next.js on Vercel
**Overall Health Score: 38/100**

> **Important context:** joinswingclub.com is a **golf swing feedback app** (not a dance club). Bilingual EN/JA. Founder: Daiki.

---

## Execution Notes

| Feature | Agent Used | Data Source | Status |
|---|---|---|---|
| Full Audit | general-purpose agent | Bash + WebFetch live crawl | ✅ Complete (manual analysis) |
| Technical | seo-technical agent | Bash + WebFetch live crawl | ⚠️ Agent lacked Bash; data collected via main context |
| Content | seo-content agent | WebFetch live pages | ✅ Complete (manual analysis) |
| Schema | seo-schema agent | HTML extraction + regex | ✅ Complete (no schema found → generated recommendations) |
| Images | seo-geo agent (images prompt) | WebFetch HTML | ✅ Complete |
| GEO | seo-geo agent | curl + WebFetch | ✅ Complete |
| Sitemap | seo-sitemap agent | curl raw XML | ✅ Complete |
| Hreflang | general-purpose agent | curl + WebFetch | ✅ Complete |
| Plan | general-purpose agent | Site analysis + strategy | ✅ Complete |

**Caveat:** Background seo-technical and other specialized agents were launched but the first one reported it lacked Bash tool access. All analysis was therefore conducted by the main context using Bash, curl, and WebFetch directly against the live site. Data is real and current as of 2026-03-13 03:30 GMT.

---

## Feature-by-Feature Results

---

### 1. FULL AUDIT
**Raw file:** `reports/raw/claude-seo-audit-2026-03-13.md`
**Score: 38/100**

**Top findings:**
- Site is modern (Next.js/Vercel) but has a critical domain identity crisis: `og:url` and ALL blog post canonicals point to `justswing.club` (a different domain), not `joinswingclub.com`
- Zero schema markup anywhere on the site
- No hreflang despite full bilingual /en/ /ja/ structure
- Blog posts not in sitemap; blog content may be client-side rendered (not visible to crawlers)
- 307 Temporary redirects on root and www (should be 308/301)

**Confidence:** HIGH (all data from live curl/WebFetch — real server responses)

---

### 2. TECHNICAL SEO
**Raw file:** `reports/raw/claude-seo-technical-2026-03-13.md`
**Score: 50/100**

**Critical findings:**

| Issue | Severity | Data |
|---|---|---|
| og:url = justswing.club | CRITICAL | Extracted from HTML |
| Blog canonical = justswing.club | CRITICAL | Verified on blog post page |
| 307 Temporary redirect (root + www) | HIGH | `curl -I` HTTP headers |
| Zero JSON-LD schema | CRITICAL | regex scan → empty |
| No hreflang | CRITICAL | regex scan → empty |
| Missing CSP, X-Frame-Options headers | MEDIUM | `curl -I` response |
| Images: PNG not WebP | HIGH | Inferred from <img> src attributes |
| No width/height on images | HIGH | HTML analysis |

**Key data points (verbatim):**
- Root response: `HTTP/2 307 location: /en` (Vercel, HSTS present)
- HTTP→HTTPS: `HTTP/1.0 308 Permanent Redirect Location: https://joinswingclub.com/`
- HSTS: `max-age=63072000` (no includeSubDomains/preload)
- robots.txt: `User-agent: * Allow: / Sitemap: https://joinswingclub.com/sitemap.xml`

**Confidence:** HIGH (live HTTP headers, raw HTML extraction)
**Caveat:** Core Web Vitals not measurable via curl; estimated from asset patterns

---

### 3. CONTENT & E-E-A-T
**Raw file:** `reports/raw/claude-seo-content-2026-03-13.md`
**E-E-A-T Score: 35/100 | Citation Readiness: 20/100**

**Key findings:**
- H1: "Play Better Golf ⛳️ No Coaches. Just Community." — brand-focused, not keyword-focused
- 9 blog posts all attributed to "By JustSwingClub" (brand, no individual author)
- Founder Daiki: 8 months golf experience — minimal expertise for a golf instruction site
- 5 blog posts published same day (Feb 25, 2026) — signals batch/AI-generated content
- Blog article body = `dangerouslySetInnerHTML:{"__html":""}` in initial HTML — CSR content
- Blog post titles are NOT title-cased ("how to analyze your own golf swing")
- No FAQ sections, no expert quotes, no statistics, no external citations

**Confidence:** HIGH for structural findings; MEDIUM for content depth (body text not crawlable via curl/WebFetch without JS)

---

### 4. SCHEMA MARKUP
**Raw file:** `reports/raw/claude-seo-schema-2026-03-13.md`
**Score: 0/100**

**Finding:** Zero schema markup found on any page tested (homepage, blog index, about, blog post).

**Extraction method:**
```python
# regex against raw curl HTML of /en/:
re.findall(r'<script[^>]*type=["\'']application/ld\+json["\'].*?</script>', html, re.DOTALL)
# Result: [] (empty)
```

**Schema types recommended (with full JSON-LD generated in raw file):**
1. `SoftwareApplication` / `WebApplication` — enables app install rich result
2. `Organization` — Knowledge Panel, sitelinks
3. `BlogPosting` — Article rich results (all 9 posts need this)
4. `HowTo` — Step-by-step rich results (high CTR)
5. `FAQPage` — FAQ expandable in SERP

**Rich results currently achievable: 0 out of 5**

**Confidence:** HIGH (direct HTML extraction confirms absence)

---

### 5. IMAGE SEO
**Raw file:** `reports/raw/claude-seo-images-2026-03-13.md`
**Score: 35/100**

**All 8 images audited:**

| Image | Alt | Format | CLS Risk | Lazy Load |
|---|---|---|---|---|
| /logo/logo.svg | "JoinSwingClub" ✅ | SVG ✅ | ❌ no w/h | ❌ |
| flagcdn.com us.png | "English" ✅ | PNG ❌ | ❌ | ❌ |
| flagcdn.com us.png | "English" (DUPE) ⚠️ | PNG ❌ | ❌ | ❌ |
| home-en-1.png | "Explore swings" ⚠️ | PNG ❌ | ❌ | ❌ |
| home-en-2.png | "Explore swings" (DUPE) ❌ | PNG ❌ | ❌ | ❌ |
| home-en-4.png | "Get feedback" ⚠️ | PNG ❌ | ❌ | ❌ |
| home-en-3.png | "Explore feedback" ⚠️ | PNG ❌ | ❌ | ❌ |
| /logo/logo.svg | "JoinSwingClub" ✅ | SVG ✅ | ❌ | ❌ |

**Quick win:** Switch from `<img>` to Next.js `<Image>` component — resolves WebP conversion, lazy loading, and CLS in ~8 hours of dev work.

**Confidence:** HIGH (direct HTML extraction)
**Caveat:** Actual file sizes not measured (would need curl -I per image URL)

---

### 6. GEO (Generative Engine Optimization)
**Raw file:** `reports/raw/claude-seo-geo-2026-03-13.md`
**Score: 22/100**

**Key findings:**

| Check | Status | Detail |
|---|---|---|
| AI crawler access (GPTBot etc) | ✅ OPEN | `User-agent: * Allow: /` |
| llms.txt | ❌ ABSENT | HTTP 500 on /llms.txt |
| Brand entity consistency | ❌ SPLIT | joinswingclub.com vs justswing.club |
| Homepage passage citability | 40/100 | Present but shallow |
| Blog citability | ~35/100 | Content may not render for crawlers |
| FAQPage schema | ❌ ABSENT | Critical for AI Overviews |
| HowTo schema | ❌ ABSENT | Missed opportunity for instructional content |

**Biggest GEO risk:** The brand identity split between joinswingclub.com and justswing.club prevents AI systems from building a coherent entity model for the brand. Until og:url and blog canonicals are fixed, AI systems may associate blog content with justswing.club, not joinswingclub.com.

**Confidence:** HIGH for crawlability checks; MEDIUM for citability scoring (estimated, not measured from SERP appearances)

---

### 7. SITEMAP
**Raw file:** `reports/raw/claude-seo-sitemap-2026-03-13.md`
**Score: 45/100**

**Raw sitemap stats:**
- URLs: 24
- lastmod dates: 0 (NONE)
- Blog posts included: 0 of 9
- Hreflang annotations: NONE
- Sitemap index: NO (flat file)
- Declared in robots.txt: YES ✅
- Accessible: YES ✅
- Valid XML: YES ✅

**Sitemap has correct structure but critical content gaps.** The 9 blog posts (~18 bilingual URLs) are entirely absent from the sitemap. This is likely causing slow/incomplete blog indexation.

**Confidence:** HIGH (raw curl of sitemap.xml)

---

### 8. HREFLANG
**Raw file:** `reports/raw/claude-seo-hreflang-2026-03-13.md`
**Score: 0/100**

**Finding:** ZERO hreflang tags found across all tested pages.

```bash
# Extraction:
curl -sL https://joinswingclub.com/en/ | grep -o '<link[^>]*hreflang[^>]*>'
# Result: (empty)
```

**Impact:** The site has a complete bilingual structure (/en/ + /ja/) for 11+ page types, but no hreflang signals whatsoever. Google must guess which version to serve to which users. Japanese users may receive English pages; English users may see Japanese pages.

**Fix effort:** ~6 hours via Next.js `generateMetadata` alternates API. Full implementation code provided in raw report.

**Confidence:** HIGH (confirmed via regex on raw HTML)

---

### 9. PLAN (SEO Strategy)
**Raw file:** `reports/raw/claude-seo-plan-local-2026-03-13.md`

**90-Day Roadmap summary:**

**Month 1 — Fix Foundation:**
- Fix justswing.club domain references (og:url, canonical) — Week 1
- Add SoftwareApplication + Organization schema — Week 2
- Add BlogPosting schema to all posts — Week 3-4
- Change 307 → 308 redirects — Week 1

**Month 2 — Unlock Bilingual:**
- Implement hreflang in Next.js (6h effort) — Week 5-6
- Add all blog posts to sitemap with lastmod — Week 7
- Publish 4 new high-intent blog posts — Week 7-8

**Month 3 — Authority + AI:**
- Add author bios with credentials — Week 9
- Enable SSR for blog content bodies — Week 10
- Create /llms.txt — Week 10
- Build 5+ quality backlinks — Week 11-12

**Japanese market opportunity:** Japan has ~9.8M golfers. With hreflang + Japanese content, organic traffic could include a significant JP share within 90 days.

**Confidence:** HIGH for strategy; MEDIUM for traffic projections (no access to GSC data or keyword tool)

---

## TOP CRITICAL ACTIONS (by ROI)

| Rank | Action | Effort | Impact |
|---|---|---|---|
| 1 | Fix og:url + blog canonicals to joinswingclub.com | 2-3 hours | CRITICAL — fixes duplicate content, brand identity |
| 2 | Add SoftwareApplication schema (homepage) | 4 hours | HIGH — app rich results, AI entity recognition |
| 3 | Implement hreflang (Next.js generateMetadata) | 6 hours | HIGH — unlocks Japanese market |
| 4 | Add BlogPosting schema to all 9 posts | 4 hours | HIGH — article rich results |
| 5 | Add blog posts to sitemap + lastmod | 2 hours | HIGH — blog indexation |
| 6 | Enable SSR for blog bodies | 8-16 hours | HIGH — makes blog content crawlable |
| 7 | Switch <img> → Next.js <Image> | 8 hours | MEDIUM — WebP, lazy load, CLS fix |
| 8 | Change 307 → 308 redirects (Vercel) | 1 hour | MEDIUM — link equity |
| 9 | Create /llms.txt | 1 hour | MEDIUM — AI search visibility |
| 10 | Add author bios to blog posts | 4 hours | MEDIUM — E-E-A-T |

---

## RAW ARTIFACTS

| Feature | Raw Report File |
|---|---|
| Full Audit | `reports/raw/claude-seo-audit-2026-03-13.md` |
| Technical | `reports/raw/claude-seo-technical-2026-03-13.md` |
| Content | `reports/raw/claude-seo-content-2026-03-13.md` |
| Schema | `reports/raw/claude-seo-schema-2026-03-13.md` |
| Images | `reports/raw/claude-seo-images-2026-03-13.md` |
| GEO | `reports/raw/claude-seo-geo-2026-03-13.md` |
| Sitemap | `reports/raw/claude-seo-sitemap-2026-03-13.md` |
| Hreflang | `reports/raw/claude-seo-hreflang-2026-03-13.md` |
| Plan | `reports/raw/claude-seo-plan-local-2026-03-13.md` |

---
*All data collected from live site: 2026-03-13 03:29–03:32 GMT via curl + WebFetch*
