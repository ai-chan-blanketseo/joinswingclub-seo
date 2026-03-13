# Strategic SEO Plan — joinswingclub.com
**Date:** 2026-03-13
**Tool:** Claude SEO Plan Agent (general-purpose) + Site Analysis
**Site Type:** Golf Swing Feedback App (Mobile, iOS) — English & Japanese markets
**Note:** "Local SEO" plan adapted — JoinSwingClub is an app business, not a brick-and-mortar location. Plan focuses on app SEO, golf niche SEO, and international (EN/JA) strategy.

---

## SITE CONTEXT (from analysis)

- **Product:** iOS app for golfers to share swing videos and get community feedback
- **Founder:** Daiki (solo founder, ~8 months golfing experience)
- **Markets:** English-speaking golfers (US/AU/UK) + Japanese golfers
- **URL structure:** /en/ and /ja/ bilingual
- **Platform:** Next.js on Vercel
- **App Store:** https://apps.apple.com/app/id6756271694
- **Competing with:** Golf coaching apps, YouTube tutorials, r/golf, GolfWRX community
- **Business model:** Free app (community feedback) + likely paid mentor/pro features

---

## CURRENT SEO BASELINE

| Metric | Status |
|---|---|
| Domain authority | Unknown (new site) |
| Indexed pages | ~24 (sitemap count) |
| Blog posts | 9 EN posts (JA unknown) |
| Schema markup | 0 (none) |
| Hreflang | 0 (none despite bilingual) |
| Blog post in sitemap | 0 of 9 |
| Canonical correctness | ❌ (points to wrong domain) |
| Core SEO health | ~50/100 |

---

## KEYWORD RESEARCH

### Primary Keywords (High Intent)

| Keyword | Est. Monthly Volume | Difficulty | Priority |
|---|---|---|---|
| golf swing feedback app | 500-1K | Medium | P1 |
| golf swing analysis app | 1K-5K | High | P1 |
| golf swing community | 500-1K | Low-Medium | P1 |
| how to get golf swing feedback | 200-500 | Low | P1 |
| golf swing improvement app free | 200-500 | Low | P1 |

### Long-Tail Keywords (Quick Wins)

| Keyword | Est. Monthly Volume | Difficulty | Priority |
|---|---|---|---|
| how to analyze your own golf swing | 1K-5K | Low | P1 |
| free golf swing feedback | 200-500 | Low | P1 |
| golf swing tips for beginners | 5K-10K | Medium | P2 |
| how to fix golf swing | 5K-10K | Medium | P2 |
| golf community feedback | 100-200 | Very Low | P1 |
| golf swing app ios | 200-500 | Low | P1 |
| golf swing video analysis | 1K-5K | Medium | P2 |
| beginner golf swing analysis | 500-1K | Low | P1 |

### Japanese Market Keywords

| Keyword (Japanese) | Meaning | Priority |
|---|---|---|
| ゴルフスイング フィードバック | golf swing feedback | P1 |
| ゴルフスイング 分析 アプリ | golf swing analysis app | P1 |
| ゴルフ コミュニティ | golf community | P2 |
| ゴルフ 上達 アプリ | golf improvement app | P1 |
| ゴルフスイング 動画 共有 | golf swing video sharing | P2 |

---

## 90-DAY SEO ROADMAP

### MONTH 1: Foundation Fixes (Critical Technical)

**Week 1-2: Fix Breaking Issues**

1. Fix og:url — change `https://justswing.club` → `https://joinswingclub.com` (1 hour)
2. Fix ALL blog post canonical URLs — change from justswing.club → joinswingclub.com (2 hours)
3. Change root 307 redirect → 308 permanent redirect (1 hour, Vercel config)
4. Change www 307 redirect → 308 permanent redirect (1 hour)

**Week 3-4: Schema Markup**

5. Add `SoftwareApplication` schema to homepage (4 hours)
6. Add `Organization` schema site-wide (2 hours)
7. Add `BlogPosting` schema to all 9 blog posts (4 hours)
8. Add `FAQPage` schema to homepage if FAQ section added (2 hours)

**Month 1 KPIs:**
- 0 crawl errors from canonical issues
- 5 schema types implemented
- App store rich result appearing in mobile SERPs

### MONTH 2: Content & Hreflang

**Week 5-6: Hreflang Implementation**

9. Implement hreflang via Next.js `generateMetadata` for all 24 pages (6 hours)
10. Add hreflang annotations to sitemap.xml (4 hours)
11. Verify with Google Search Console International Targeting report

**Week 7-8: Sitemap & Content**

12. Add all 9 blog posts (×2 languages = 18 URLs) to sitemap with lastmod dates (2 hours)
13. Remove trailing slash inconsistency in sitemap URLs (1 hour)
14. Publish 4 new high-intent blog posts:
    - "Best Free Golf Swing Analysis Apps in 2026" (targets competitive keyword)
    - "How to Give Golf Swing Feedback to Other Players"
    - "JoinSwingClub vs [Competitor]: Which Golf Community is Better?"
    - Japanese version of top-performing EN post

**Month 2 KPIs:**
- Hreflang validated in GSC
- Sitemap coverage: 24 → 42+ URLs
- 4 new blog posts published

### MONTH 3: Authority & GEO

**Week 9-10: Blog Content Depth**

15. Add author bio section with Daiki's details to all blog posts
16. Add expert quotes or external citations to top 3 blog posts
17. Implement HowTo schema for instructional posts
18. Create `/llms.txt` for AI crawler guidance

**Week 11-12: Link Building & App SEO**

19. Submit to golf app directories and review sites:
    - AppAdvice.com golf category
    - CNET App reviews
    - golf.com community section
    - MyGolfSpy forums
20. Guest post pitch to golf blogs with original data (community feedback stats)
21. Reddit presence: r/golf, r/golfswing community participation
22. Enable server-side rendering for blog article bodies

**Month 3 KPIs:**
- 5+ quality backlinks acquired
- Blog article bodies SSR (detectable in crawl)
- GEO score improvement to 40+/100

---

## CONTENT STRATEGY

### Blog Content Pillars

**Pillar 1: Swing Analysis (Target: Beginners)**
- "How to Record Your Golf Swing for Analysis" (target: 1K+ searches)
- "What to Look for in Your Golf Swing Video"
- "Common Beginner Golf Swing Mistakes" (already published — expand)

**Pillar 2: App & Community (Target: Brand/App awareness)**
- "Why Community Feedback Beats Golf Lessons for Beginners"
- "How JoinSwingClub Works" (already published — expand + schema)
- "Real Golfer Swings Improved with Community Feedback" (case studies)

**Pillar 3: Golf Technique (Target: Ongoing traffic)**
- Grip series, setup series, swing plane series
- Seasonal content: "Start of season swing check"
- "Golf swing improvement in 30 days" challenge content

### Japanese Content Strategy

- Translate/localize top 3 EN blog posts
- Create Japan-specific content: Japanese golf culture, driving range tips
- Target Japanese golf keywords with Japanese-native copywriter (not machine translation)

---

## TECHNICAL SEO CHECKLIST

### Quick Wins (< 1 day each)

- [ ] Fix og:url to correct domain
- [ ] Fix blog canonical URLs
- [ ] Change 307 → 308 redirects
- [ ] Create /llms.txt
- [ ] Add blog posts to sitemap with lastmod
- [ ] Add SoftwareApplication schema

### Medium Effort (1-3 days)

- [ ] Implement hreflang in Next.js layout
- [ ] Switch <img> → Next.js <Image> component
- [ ] Add BlogPosting schema to all posts
- [ ] Add author bio component to blog posts
- [ ] Enable SSR for blog article bodies

### Larger Projects (1+ week)

- [ ] Consolidate justswing.club → joinswingclub.com redirect
- [ ] Build FAQ section on homepage
- [ ] Create comparison landing page
- [ ] Japanese blog content creation

---

## KPI TRACKING SETUP

### Google Search Console
- Verify joinswingclub.com (/en and /ja separately if needed)
- Monitor: Total impressions, clicks, average position
- Track: Hreflang errors, coverage report, Core Web Vitals

### Key Metrics to Watch Monthly

| KPI | Target (Month 3) |
|---|---|
| Organic clicks/month | +200% vs baseline |
| Pages indexed | 40+ |
| Average position (golf swing keywords) | Top 30 |
| Core Web Vitals (LCP) | < 2.5s |
| Schema rich results | 3+ types showing |
| Japanese traffic share | 20%+ of organic |

---

## COMPETITIVE LANDSCAPE

### Direct Competitors to Analyze

1. **18Birdies** — Golf GPS + community app (high DA)
2. **Arccos Golf** — Analytics-focused
3. **SwingU** — Golf GPS with swing tips
4. **GolfWRX** — Community forum (very high DA)
5. **YouTube golf channels** — Compete for informational queries

### Differentiation to Emphasize in SEO

- "Free community feedback" (vs paid coaching apps)
- "Real feedback from real golfers" (vs AI analysis)
- "Beginner-friendly" (underserved segment)
- Bilingual (EN+JA) community (unique positioning in Japanese market)

---

## APP STORE SEO (ASO) — Complementary

While outside traditional web SEO, ASO improvements support organic visibility:

1. **Title:** "JoinSwingClub - Golf Swing App" (include keyword)
2. **Subtitle:** "Community Feedback & Analysis"
3. **Keywords:** golf swing, swing feedback, golf community, swing analysis
4. **Screenshots:** Add text overlays showing key features
5. **Rating generation:** Prompt satisfied users to rate in-app

---
*Analysis based on: 2026-03-13 site crawl + WebFetch data*
