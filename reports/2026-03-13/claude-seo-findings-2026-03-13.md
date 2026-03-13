# Claude SEO Findings — JoinSwingClub (2026-03-13)

## Scope
- Target: https://joinswingclub.com
- Objective: practical feature test of Claude-based SEO workflow
- Repo target: JoinSwingClub-seo ("JSC git")

## Executive Summary
Claude performed strongly for technical + content diagnostics and produced actionable, prioritized recommendations quickly. Biggest gaps are external data integrations (rankings, backlinks, keyword volumes).

## Features Attempted & Outcomes
- Full audit workflow: **Worked**
- Technical checks: **Worked**
- Content/E-E-A-T review: **Worked**
- Schema review: **Worked**
- Image optimization review: **Worked**
- GEO/AI-search readiness review: **Worked**
- Sitemap checks: **Worked**
- hreflang checks: **Worked**
- Strategic planning output: **Worked**

## High-Impact Findings (sample)
1. `og:url` domain mismatch (critical social/search signal issue)
2. Redirect hygiene issues (307 where 301 is expected)
3. `sitemap_index.xml` error state
4. `/llms.txt` error state
5. Missing author attribution and thin trust signals
6. No schema coverage across core pages
7. Missing hreflang despite EN/JA context
8. Blog discovery issues in sitemap

## Quality / UX Notes
- Output quality: high, specific, and implementation-oriented
- Time-to-insight: fast enough for practical audits
- Strength: contextual reasoning over page-level content, not just crawler metadata

## Limits Observed
- No direct ranking/volume/backlink intelligence without external integrations
- Better for SMB/startup-scale audits than very large enterprise estates
- Point-in-time analysis unless scheduled for recurring checks

## Recommended Workflow (Practical)
1. Run full Claude audit for issue discovery + prioritization
2. Convert critical/high items into implementation tickets
3. Pair with GSC + external keyword/backlink data for measurement
4. Re-run monthly or post-release and compare diffs

## What to Automate Next
- Scheduled monthly re-audit with changelog diff
- Alert when critical regressions reappear
- Integrate Search Console + keyword source for validation layer
