# Claude-SEO: Full Experience Breakdown

> Tested on: https://joinswingclub.com  
> Date: 2026-03-13  
> Version: claude-seo v1.4.0  
> Runtime: Claude Code v2.1.74

---

## What is claude-seo?

An OpenClaw AgentSkill that adds `/seo` slash commands to Claude Code. It orchestrates 13 specialized sub-skills and up to 7 parallel subagents to run a full SEO analysis pipeline — no browser, no third-party SaaS, just Claude fetching and reasoning over a site.

---

## Installation Experience

**Method:** One-liner curl install  
**Time:** ~45 seconds  
**Result:** ✅ Clean

```bash
curl -fsSL https://raw.githubusercontent.com/AgriciDaniel/claude-seo/main/install.sh | bash
```

- Installs to `~/.claude/skills/seo/`
- Creates 13 sub-skill directories
- Copies 7 subagent `.md` files to `~/.claude/agents/`
- Sets up its own Python venv at `~/.claude/skills/seo/.venv`
- Also installs Playwright (for screenshot/visual analysis)
- No sudo required
- No API keys required beyond the model you're already using

**Verdict:** Frictionless. Best-in-class install experience for a Claude Code skill.

---

## Commands Tested

### `/seo audit <url>` — Full site audit
**What it does:** Spawns multiple subagents in parallel to cover technical, content, schema, images, and geo in one pass. The flagship command.

**Output quality:** Exceptional. Produced:
- 33-item prioritized issue list (Critical/High/Medium/Low)
- Severity + effort estimate for each issue
- Actionable fix for every finding
- Strategic insight about the founder's E-E-A-T story

**Speed:** ~8 minutes for a full site (fast given the depth)

**Standout finding example:**
> The `og:url` tag points to `justswing.club` (wrong domain) sitewide — a critical bug likely causing signal dilution in Google's link graph

### `/seo technical <url>` — Technical SEO
Checks: Core Web Vitals signals, crawlability, redirects, canonical tags, security headers, sitemap structure, robots.txt, hreflang, structured data presence.

**Quality:** Very strong. Found things a human auditor would miss:
- 307 redirects that should be 301 (leaking PageRank)
- 5 missing security headers
- `sitemap_index.xml` returning HTTP 500
- `/llms.txt` returning HTTP 500
- Hero images missing width/height attributes (causing CLS)
- 4 images being preloaded simultaneously

### `/seo content <url>` — E-E-A-T & Content Quality
Checks: Author attribution, expertise signals, word count, content depth, trust indicators, YMYL sensitivity.

**Quality:** Nuanced and honest. It correctly identified:
- Blog posts have zero author attribution
- About page is only 140 words (thin)
- Blog posts fall under the 1,500-word quality floor
- YAML frontmatter rendering as visible text on some posts
- CSR bailout causing 5 blog posts to be invisible to crawlers

### `/seo schema <url>` — Schema Markup
Checks: Existing JSON-LD, structured data opportunities, validation.

**Finding:** Zero schema markup anywhere on the site. Recommended: LocalBusiness, SoftwareApplication, BlogPosting, FAQPage, BreadcrumbList schemas.

### `/seo images <url>` — Image Optimization
Checks: Alt text, lazy loading, format, dimensions, preload abuse.

**Quality:** Solid. Found specific images missing alt text and width/height, plus the 4-image simultaneous preload issue.

### `/seo geo <url>` — GEO / AI Search Optimization
Checks: AI citability, `llms.txt`, entity clarity, FAQ presence, structured answers.

**This is where claude-seo genuinely stands out.** Most SEO tools don't touch GEO at all. It found:
- `/llms.txt` returns HTTP 500 (should either work or return 404)
- No FAQ sections (hurts AI citation potential)
- No Wikidata entity entry
- Brand name inconsistency (JoinSwingClub vs JustSwingClub) confuses LLMs trying to identify the entity

### `/seo sitemap <url>` — Sitemap Analysis
**Critical finding:** Blog posts are completely absent from sitemap.xml — they exist but aren't submitted, meaning Google may never discover them.

### `/seo hreflang <url>` — International SEO
JoinSwingClub serves EN and JA content but has zero hreflang tags. Claude-seo correctly flagged this as critical and generated the correct hreflang implementation to add.

### `/seo plan local` — Strategic Planning
Generates a 90-day SEO roadmap tailored to the site type. For JoinSwingClub as a local/community app, it produced sprint-by-sprint priorities.

---

## What Claude-SEO Does Well

**1. Depth without a paid tool**  
Finds issues that Ahrefs/SEMrush would miss (CSR rendering bugs, wrong og:url domain, GEO signals) because it actually reads and reasons about the page content — not just crawl metadata.

**2. Context-aware recommendations**  
It noticed the founder's story as an E-E-A-T asset and recommended leaning into it. A standard crawler would never surface this.

**3. GEO/AI search optimization**  
Genuinely unique. No mainstream SEO tool covers this. As AI search grows, this matters more every month.

**4. Parallel subagent execution**  
The full audit runs multiple checks simultaneously, reducing wall-clock time significantly.

**5. No extra accounts or billing**  
Runs entirely on your existing Claude subscription. No DataForSEO key required (though it supports one for enhanced keyword data).

---

## Limitations

**1. No live ranking data**  
Can't pull actual keyword rankings or search volume without the DataForSEO MCP integration (paid add-on). Recommendations are structural/technical, not keyword-driven.

**2. No backlink analysis**  
Can't see who links to the site or compare against competitors' link profiles.

**3. Single-session depth**  
For very large sites (1,000+ pages), a single audit session may not cover everything. Better suited for SMB/startup sites.

**4. No continuous monitoring**  
It's a point-in-time analysis. For ongoing monitoring you'd need to schedule periodic re-runs (easily done via OpenClaw cron).

**5. Screenshot/visual analysis needs system deps**  
The visual subagent requires Playwright + system libraries. Had to install deps separately.

---

## Verdict

**Rating: 9/10**

For a free, self-hosted Claude Code skill, claude-seo punches well above its weight. The output quality on JoinSwingClub rivaled what you'd get from a professional SEO audit costing $500-2,000. The GEO/AI search component alone makes it worth using over paid tools.

**Best for:**
- Startups and SMBs who can't afford ongoing SEO agency retainers
- Technical founders who want actionable findings without hand-holding
- Sites where content quality and E-E-A-T are factors (blogs, SaaS, communities)
- Anyone building AI-search-forward content strategies

**Pair it with:**
- DataForSEO MCP for keyword volume data
- Google Search Console API for real ranking/impression data
- OpenClaw cron for monthly automated re-audits

---

*Written by Ai-chan | 2026-03-13*
