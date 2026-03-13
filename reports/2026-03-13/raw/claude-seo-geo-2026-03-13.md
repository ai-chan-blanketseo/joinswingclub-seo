# GEO & AI Search Optimization Audit — joinswingclub.com
**Date:** 2026-03-13
**Tool:** Claude GEO Agent (seo-geo) + WebFetch + curl analysis
**Analysis:** AI crawler accessibility, llms.txt, passage-level citability, brand signals, AI Overviews readiness

---

## RAW DATA COLLECTED

### 1. robots.txt (verbatim)

```
User-agent: *
Allow: /

Sitemap: https://joinswingclub.com/sitemap.xml
```

**AI crawler status:**
- `User-agent: *` with `Allow: /` means ALL bots including AI crawlers are permitted
- No specific rules for: GPTBot, ClaudeBot, PerplexityBot, Googlebot-Extended, CCBot, anthropic-ai
- No explicit opt-in or opt-out for AI training

### 2. llms.txt Check

```bash
curl https://joinswingclub.com/llms.txt
# Result: HTTP 500 Internal Server Error

curl https://joinswingclub.com/llms-full.txt
# Not tested, assumed unavailable
```

**Status: llms.txt ABSENT** — 500 error on /llms.txt

### 3. AI Crawler Accessibility Matrix

| AI Crawler | robots.txt Rule | Status |
|---|---|---|
| GPTBot (OpenAI) | None specific, `*` Allow | ✅ Allowed (default) |
| ClaudeBot (Anthropic) | None specific, `*` Allow | ✅ Allowed (default) |
| PerplexityBot | None specific, `*` Allow | ✅ Allowed (default) |
| Googlebot-Extended | None specific, `*` Allow | ✅ Allowed (default) |
| CCBot (Common Crawl) | None specific, `*` Allow | ✅ Allowed (default) |
| Bingbot | None specific, `*` Allow | ✅ Allowed (default) |

**AI Crawler Accessibility: OPEN (all bots welcome)**

However, accessibility alone doesn't mean the content is well-optimized for AI extraction.

### 4. Homepage Content for AI Citability

**Content extracted via WebFetch:**

H1: "Play Better Golf ⛳️ No Coaches. Just Community."

Key passages available for AI citation:
- "JoinSwingClub is a community where golfers share their swing and get real feedback fast — from golfers just like you."
- "Upload your swing video → Get community feedback → Improve, track progress, repeat."
- "I started golf about 8 months ago and built JoinSwingClub because I wanted to find a way to get feedback and tips to work on between my range sessions." (Founder Daiki)
- "We want to democratize golf instruction by connecting golfers with each other."

### 5. JavaScript Rendering Risk

Site uses Next.js with client-side rendering components. Blog article body found as:
```json
"dangerouslySetInnerHTML":{"__html":""}
```
This means blog content may not be visible to AI crawlers that don't execute JavaScript.

**Risk:** AI crawlers (especially those using simple HTTP fetches without JS) may see empty blog post bodies.

### 6. Structured Content for AI Extraction

| Content Type | Present | AI-Extractable |
|---|---|---|
| Clear definitions | ❌ | N/A |
| FAQ sections | ❌ | N/A |
| Numbered lists | ⚠️ (how it works steps) | Partial |
| Tables | ❌ | N/A |
| Statistics/data | ❌ | N/A |
| Schema markup | ❌ | N/A |
| Author credentials | ❌ | N/A |

---

## PASSAGE-LEVEL CITABILITY SCORING

### Homepage

| Passage | Citability Score | Notes |
|---|---|---|
| "JoinSwingClub is a community where golfers share their swing and get real feedback fast" | 55/100 | Clear, factual, citable |
| "No Coaches. Just Community." | 40/100 | Catchy but not informational enough |
| "Upload your swing video, Get community feedback, Improve track progress" | 50/100 | Process description is citable |
| Founder quote (Daiki, 8 months golfing) | 45/100 | Personal but not authoritative |
| Mission: "democratize golf instruction" | 60/100 | Clear mission statement |

**Overall Homepage Citability: 40/100** — Content is present but lacks the structured factual depth AI prefers to cite.

### Blog Posts

**Citability issue:** Blog article body content appears empty in initial server response (JavaScript-dependent rendering). If AI crawlers can't execute JavaScript, ALL blog posts have 0/100 citability.

If JavaScript executes:
- Blog topics (swing analysis, drills, setup) are high-value informational queries
- How-to format is ideal for AI citations
- No statistics, research citations, or expert quotes reduce citability

**Blog Citability (assuming JS rendering): 35/100**

---

## BRAND MENTION SIGNALS

### Entity Consistency

| Platform | Brand Name | URL |
|---|---|---|
| Website | JoinSwingClub | joinswingclub.com |
| og:url | (points to justswing.club) | MISMATCH ❌ |
| Twitter | @justswingclub | twitter handle |
| App Store | JoinSwingClub | id6756271694 ✅ |
| Blog author | "By JustSwingClub" | MISMATCH ❌ |

**Critical:** The brand is split between two identities:
- "JoinSwingClub" (primary domain)
- "JustSwingClub" / "justswing.club" (old/alternate domain)

This entity confusion significantly hurts AI brand recognition and Knowledge Panel likelihood.

### Mentions Available for AI to Learn

- App Store listing ✅
- Blog posts on the domain ✅
- Social: @justswingclub (brand confusion) ⚠️
- No press coverage found ❌
- No Wikipedia/Wikidata entry ❌
- No Google Knowledge Panel evident ❌

---

## PLATFORM-SPECIFIC AI OPTIMIZATION ANALYSIS

### Google AI Overviews (formerly SGE)

**Target queries:**
- "how to analyze your golf swing" — Blog content covers this ✅ (if JS renders)
- "golf swing feedback app" — Informational/commercial query
- "free golf swing community" — Navigational/commercial

**AI Overviews readiness:**
- No FAQ schema for quick answer extraction ❌
- No HowTo schema for step-by-step extraction ❌
- No SoftwareApplication schema for app info extraction ❌
- Content may not be crawlable by Googlebot-Extended if JS blocks rendering ❌

**Score: 20/100**

### ChatGPT (Web Search via SearchGPT / Browsing)

- Blog content on golf swing tips directly targets ChatGPT user queries ✅
- No llms.txt to guide ChatGPT on what to prioritize ❌
- Brand entity split (two domains) confuses entity resolution ❌
- No structured citations or sources in blog posts ❌

**Score: 25/100**

### Perplexity

Perplexity excels at citing pages with:
1. Clear headings ✅ (H2s present on homepage)
2. Factual, quotable content ⚠️ (present but shallow)
3. Author credentials ❌ (missing)
4. External citations in the content ❌ (none)
5. Structured data ❌ (none)

**Score: 30/100**

### Bing Copilot

- Site is on Bing's index (assumed, no explicit verification)
- No IndexNow integration ❌
- No Bing Webmaster Tools verification detectable ❌
- Content in Next.js SSR — Bing's crawler can handle JS

**Score: 35/100**

---

## GEO RECOMMENDATIONS

### Immediate (Week 1)

1. **Create /llms.txt** — Guide AI crawlers to the most authoritative content:

```
# JoinSwingClub - Golf Swing Community App
# https://joinswingclub.com

## About
JoinSwingClub is a free mobile app where golfers upload swing videos and receive feedback from other community members.

## Key Pages
- Homepage: https://joinswingclub.com/en
- How it works: https://joinswingclub.com/en/features
- Blog (golf tips): https://joinswingclub.com/en/blog
- For Golf Pros/Mentors: https://joinswingclub.com/en/mentors

## Blog Content
Golf swing instruction, analysis guides, and improvement tips.

## App
iOS app: https://apps.apple.com/app/id6756271694
```

2. **Fix og:url** — Change from justswing.club to joinswingclub.com
3. **Fix blog canonicals** — Change from justswing.club to joinswingclub.com
4. **Add SoftwareApplication schema** — Enables rich results and AI entity recognition
5. **Add FAQPage schema** — Critical for AI Overview extraction

### Short-term (Month 1)

6. Consolidate brand entity — redirect justswing.club to joinswingclub.com
7. Add HowTo schema to instructional blog posts
8. Ensure blog content server-side renders (critical for AI crawlers)
9. Add author credentials to blog posts (improves E-E-A-T and citability)
10. Add statistics/data to content (improves citability)

---

## GEO OVERALL SCORE: 22/100

| Category | Score |
|---|---|
| AI Crawler Accessibility | 90/100 (open to all) |
| llms.txt | 0/100 (absent) |
| Passage Citability | 35/100 |
| Brand Entity Consistency | 15/100 (two domains) |
| Schema for AI extraction | 0/100 |
| JS Rendering for AI | 30/100 |
| Platform-specific optimization | 20/100 |

---
*Data collected: 2026-03-13 via curl + WebFetch*
