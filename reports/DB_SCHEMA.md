# Report Database Schema & Processing Guide

> **Purpose:** Defines the relational database model for storing SEO report data from raw `.md` files, and the rules for parsing/transforming those files into database inserts.

---

## Overview

### Report File Structure (Source)

```
reports/
└── {YYYY-MM-DD}/                         ← one folder per audit session
    ├── claude-seo-findings-{date}.md       ← executive summary
    ├── claude-seo-feature-results-{date}.md ← feature-by-feature summary
    ├── claude-seo-experience-full-{date}.md ← tool/workflow review
    └── raw/
        ├── claude-seo-audit-{date}.md
        ├── claude-seo-technical-{date}.md
        ├── claude-seo-content-{date}.md
        ├── claude-seo-schema-{date}.md
        ├── claude-seo-images-{date}.md
        ├── claude-seo-geo-{date}.md
        ├── claude-seo-sitemap-{date}.md
        ├── claude-seo-hreflang-{date}.md
        └── claude-seo-plan-{date}.md
```

### Report Types Registry

| type_key       | Display Name          | Has Score | Raw File Suffix        |
|----------------|-----------------------|-----------|------------------------|
| `audit`        | Full Audit            | Yes       | `seo-audit`            |
| `technical`    | Technical SEO         | Yes       | `seo-technical`        |
| `content`      | Content & E-E-A-T     | Yes       | `seo-content`          |
| `schema`       | Schema Markup         | Yes       | `seo-schema`           |
| `images`       | Image SEO             | Yes       | `seo-images`           |
| `geo`          | GEO / AI Search       | Yes       | `seo-geo`              |
| `sitemap`      | Sitemap               | Yes       | `seo-sitemap`          |
| `hreflang`     | Hreflang / i18n       | Yes       | `seo-hreflang`         |
| `plan`         | SEO Strategy Plan     | No        | `seo-plan-local`       |
| `findings`     | Findings Summary      | No        | (summary file)         |
| `experience`   | Tool Experience       | No        | (experience file)      |

---

## Database Schema

### Table 1: `report_sessions`

One row per audit run. The top-level anchor for all related data.

```sql
CREATE TABLE report_sessions (
  id              SERIAL PRIMARY KEY,
  session_date    DATE NOT NULL,                    -- e.g. 2026-03-13
  site_url        TEXT NOT NULL,                    -- e.g. https://joinswingclub.com
  site_name       TEXT,                             -- e.g. JoinSwingClub
  platform        TEXT,                             -- e.g. Next.js on Vercel
  overall_score   SMALLINT CHECK (overall_score BETWEEN 0 AND 100),
  collected_at    TIMESTAMPTZ,                      -- timestamp from report header
  notes           TEXT,                             -- free-form context/caveats
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

  UNIQUE (session_date, site_url)
);
```

---

### Table 2: `report_type_results`

One row per report type per session. Captures per-feature scores and execution metadata.

```sql
CREATE TABLE report_type_results (
  id              SERIAL PRIMARY KEY,
  session_id      INTEGER NOT NULL REFERENCES report_sessions(id) ON DELETE CASCADE,
  type_key        TEXT NOT NULL,                    -- enum: audit, technical, content, etc.
  display_name    TEXT NOT NULL,
  score           SMALLINT CHECK (score BETWEEN 0 AND 100),  -- NULL if no score (plan, findings)
  secondary_score SMALLINT CHECK (secondary_score BETWEEN 0 AND 100), -- e.g. Citation Readiness
  secondary_score_label TEXT,                       -- label for secondary score
  agent_used      TEXT,                             -- e.g. "general-purpose agent"
  data_source     TEXT,                             -- e.g. "Bash + WebFetch live crawl"
  status          TEXT,                             -- Complete / Partial / Failed
  confidence      TEXT,                             -- HIGH / MEDIUM / LOW
  caveat          TEXT,                             -- notes on data limitations
  raw_file_path   TEXT,                             -- relative path to source .md file
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

  UNIQUE (session_id, type_key)
);
```

---

### Table 3: `findings`

Individual findings/issues discovered. Each row is one discrete SEO problem.

```sql
CREATE TABLE findings (
  id              SERIAL PRIMARY KEY,
  session_id      INTEGER NOT NULL REFERENCES report_sessions(id) ON DELETE CASCADE,
  result_id       INTEGER REFERENCES report_type_results(id) ON DELETE SET NULL,
  issue_id        TEXT,                             -- e.g. C1, H2, M5, L1
  severity        TEXT NOT NULL CHECK (severity IN ('CRITICAL','HIGH','MEDIUM','LOW','INFO')),
  category        TEXT,                             -- e.g. "Canonical", "Schema", "Images"
  title           TEXT NOT NULL,                    -- short issue title
  description     TEXT,                             -- detailed explanation
  data_evidence   TEXT,                             -- raw data that confirms the finding
  impact          TEXT,                             -- business/SEO impact description
  status          TEXT DEFAULT 'open' CHECK (status IN ('open','in_progress','resolved','wont_fix')),
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_findings_session ON findings(session_id);
CREATE INDEX idx_findings_severity ON findings(severity);
CREATE INDEX idx_findings_status ON findings(status);
```

---

### Table 4: `recommendations`

Actionable items with effort and priority. May be tied to one or more findings.

```sql
CREATE TABLE recommendations (
  id              SERIAL PRIMARY KEY,
  session_id      INTEGER NOT NULL REFERENCES report_sessions(id) ON DELETE CASCADE,
  result_id       INTEGER REFERENCES report_type_results(id) ON DELETE SET NULL,
  priority_rank   SMALLINT,                         -- 1 = highest ROI
  title           TEXT NOT NULL,
  description     TEXT,
  effort_hours_min NUMERIC(5,1),                    -- e.g. 1.0
  effort_hours_max NUMERIC(5,1),                    -- e.g. 8.0 (for ranges like "4-8 hours")
  impact_level    TEXT CHECK (impact_level IN ('CRITICAL','HIGH','MEDIUM','LOW')),
  timeframe       TEXT,                             -- e.g. "Week 1", "Month 2"
  phase           TEXT,                             -- e.g. "Month 1 — Fix Foundation"
  status          TEXT DEFAULT 'pending' CHECK (status IN ('pending','in_progress','done','deferred')),
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_recs_session ON recommendations(session_id);
CREATE INDEX idx_recs_priority ON recommendations(priority_rank);
```

---

### Table 5: `scorecard_items`

Sub-category scores within a report type (e.g. Technical SEO breaks into Crawlability, Security, etc.).

```sql
CREATE TABLE scorecard_items (
  id              SERIAL PRIMARY KEY,
  result_id       INTEGER NOT NULL REFERENCES report_type_results(id) ON DELETE CASCADE,
  category        TEXT NOT NULL,                    -- e.g. "Crawlability"
  score           SMALLINT NOT NULL CHECK (score BETWEEN 0 AND 100),
  weight_pct      NUMERIC(5,2),                     -- % weight in overall score (e.g. 20.00)
  weighted_score  NUMERIC(5,2),                     -- weight_pct * score / 100
  key_issues      TEXT,                             -- comma-separated or JSON array of issue notes
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_scorecard_result ON scorecard_items(result_id);
```

---

### Table 6: `site_metadata`

Snapshot of site properties captured at time of the audit.

```sql
CREATE TABLE site_metadata (
  id              SERIAL PRIMARY KEY,
  session_id      INTEGER NOT NULL REFERENCES report_sessions(id) ON DELETE CASCADE,
  site_url        TEXT NOT NULL,
  platform        TEXT,                             -- Next.js, WordPress, etc.
  host_provider   TEXT,                             -- Vercel, Netlify, etc.
  languages       TEXT[],                           -- e.g. ['en', 'ja']
  page_count_sitemap INTEGER,
  blog_post_count INTEGER,
  has_hreflang    BOOLEAN,
  has_schema      BOOLEAN,
  has_llms_txt    BOOLEAN,
  redirect_type_root TEXT,                          -- e.g. "307", "308"
  canonical_domain TEXT,                            -- the correct canonical domain
  og_url_domain   TEXT,                             -- what og:url actually says
  has_csp         BOOLEAN,
  has_hsts        BOOLEAN,
  robots_txt_status TEXT,                           -- "open", "restricted", "blocking"
  app_store_url   TEXT,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),

  UNIQUE (session_id)
);
```

---

### Table 7: `image_audit_items`

Per-image audit details from the Images SEO report.

```sql
CREATE TABLE image_audit_items (
  id              SERIAL PRIMARY KEY,
  result_id       INTEGER NOT NULL REFERENCES report_type_results(id) ON DELETE CASCADE,
  src             TEXT NOT NULL,                    -- image src path or URL
  alt_text        TEXT,
  alt_status      TEXT CHECK (alt_status IN ('good','weak','missing','duplicate')),
  format          TEXT,                             -- PNG, WebP, SVG, AVIF, etc.
  has_width_height BOOLEAN,
  has_lazy_load   BOOLEAN,
  has_srcset      BOOLEAN,
  cls_risk        BOOLEAN,
  is_above_fold   BOOLEAN,
  notes           TEXT,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

### Table 8: `raw_data_blobs`

Stores verbatim raw data excerpts (HTTP headers, HTML snippets, XML, curl output) for audit trail and deep-dive access.

```sql
CREATE TABLE raw_data_blobs (
  id              SERIAL PRIMARY KEY,
  result_id       INTEGER NOT NULL REFERENCES report_type_results(id) ON DELETE CASCADE,
  label           TEXT NOT NULL,                    -- e.g. "Root HTTP Headers", "Sitemap XML"
  data_type       TEXT,                             -- "http_headers", "html_snippet", "xml", "json", "bash_output"
  content         TEXT NOT NULL,                    -- verbatim raw data
  source_command  TEXT,                             -- e.g. "curl -I https://joinswingclub.com"
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_blobs_result ON raw_data_blobs(result_id);
```

---

### Entity Relationship Summary

```
report_sessions
    │
    ├── site_metadata          (1:1)
    ├── report_type_results    (1:many)
    │       ├── scorecard_items    (1:many)
    │       ├── image_audit_items  (1:many)
    │       └── raw_data_blobs     (1:many)
    ├── findings               (1:many, optional FK to result)
    └── recommendations        (1:many, optional FK to result)
```

---

## Processing Rules: `.md` → Database Inserts

### Step 1: Session Discovery

**Trigger:** Detect a new `YYYY-MM-DD` folder under `reports/`.

**Extract from folder name:**
```
session_date = folder name parsed as DATE
```

**Extract from `claude-seo-feature-results-{date}.md` header block:**
```markdown
**Date:** 2026-03-13           → session_date
**Site:** https://...          → site_url (URL part before space)
**Platform:** Next.js on Vercel → platform
**Overall Health Score: 38/100** → overall_score (regex: /(\d+)\/100/)
```

**Extract `collected_at`** from last line: `*All data collected from live site: {date} {time}–{time} GMT...*`
→ Use start time, parse as UTC.

---

### Step 2: Report Type Results

**Source:** `claude-seo-feature-results-{date}.md` — Execution Notes table

**Table columns to parse:**
```
| Feature | Agent Used | Data Source | Status |
```
Map `Feature` → `type_key` using the Registry table above.

**Score extraction** — within each `### N. FEATURE_NAME` section:
- Pattern 1: `**Score: {n}/100**` → `score`
- Pattern 2: `**E-E-A-T Score: {n}/100 | Citation Readiness: {m}/100**`
  → `score = n`, `secondary_score = m`, `secondary_score_label = "Citation Readiness"`
- Pattern 3: No score line → `score = NULL`

**Confidence extraction:**
- Pattern: `**Confidence:** HIGH` → `confidence`
- Pattern: `**Caveat:** ...` → `caveat`

**raw_file_path:** Extracted from `**Raw file:** \`reports/raw/{filename}\`` lines.

---

### Step 3: Scorecard Items

**Source:** Raw report files — look for sections titled `## TECHNICAL SEO SCORECARD` or similar score tables.

**Pattern to match:**
```
| {Category} | {score}/100 | {key_issues} |
```

Also parse weighted score tables:
```
| {Category} | {weight}% | {score}/100 | {weighted} |
```

These become rows in `scorecard_items` linked to the corresponding `report_type_results` row.

---

### Step 4: Findings / Issues

**Source:** Raw report files.

**Parse `## ISSUE REGISTRY` or `## CRITICAL ISSUES` sections.**

#### Severity-level block detection:
```
### CRITICAL (Fix within 1 week)   → severity = 'CRITICAL'
### HIGH (Fix within 1 month)      → severity = 'HIGH'
### MEDIUM (Fix within 3 months)   → severity = 'MEDIUM'
### LOW (Backlog)                  → severity = 'LOW'
```

#### Issue table row pattern:
```
| {issue_id} | {title} | {impact} |
```
→ `issue_id`, `title`, `impact`

#### Inline finding pattern (non-table):
```
{n}. **{title}** — {description}
```
→ `title = bold text`, `description = rest of line`

#### Data evidence extraction:
- Code blocks immediately following a finding (` ``` ` blocks) → `data_evidence`
- Inline backtick values like `` `og:url = justswing.club` `` in issue rows

**Deduplication rule:** When merging from both summary and raw files, match on `(session_id, issue_id)` — do not create duplicate rows. If `issue_id` is absent, match on normalized `title` (lowercase, strip punctuation).

---

### Step 5: Recommendations / Actions

**Source:** Raw files and feature-results summary.

#### Priority table pattern (in `## TOP CRITICAL ACTIONS` or `## TOP 10 QUICK WINS`):
```
| {rank} | {title} | {effort} | {impact} |
```

**Effort parsing:**
- `"2-3 hours"` → `effort_hours_min=2.0, effort_hours_max=3.0`
- `"8-16 hours"` → `effort_hours_min=8.0, effort_hours_max=16.0`
- `"1 hour"` → `effort_hours_min=1.0, effort_hours_max=1.0`
- `"~6 hours"` → `effort_hours_min=6.0, effort_hours_max=6.0`

**Impact level mapping:**
- `"CRITICAL"` → `impact_level = 'CRITICAL'`
- `"HIGH"` → `impact_level = 'HIGH'`
- `"MEDIUM"` → `impact_level = 'MEDIUM'`

#### Roadmap/timeline pattern (in `## PLAN` or `## 90-Day Roadmap`):
```
**Month 1 — Fix Foundation:**       → phase
- {title} — Week {n}                → title, timeframe
```

---

### Step 6: Site Metadata

**Source:** Raw audit file (`claude-seo-audit-{date}.md`) — `## SITE OVERVIEW` table.

**Table pattern:**
```
| Field | Value |
| Site | ... |
| Platform | ... |
| Languages | ... |
```

**Boolean fields** — detect from findings:
- `has_hreflang`: TRUE if no finding with `issue_id` in `{C4, H*, ...}` about missing hreflang, else FALSE
- `has_schema`: TRUE if `Schema: NONE` not found in any page data block, else FALSE
- `has_llms_txt`: FALSE if finding mentions `/llms.txt` HTTP 500 or absent
- `has_csp`: FALSE if `CSP: ABSENT` or `Content-Security-Policy: ABSENT` in headers section
- `has_hsts`: TRUE if `strict-transport-security:` present in HTTP headers block

**Domain fields:**
- `canonical_domain`: from `canonical:` tag in HTML extraction block
- `og_url_domain`: from `og:url:` line in HTML extraction block

---

### Step 7: Image Audit Items

**Source:** `claude-seo-images-{date}.md` and image tables in audit/technical files.

**Table pattern:**
```
| {src} | {alt} | {format} | {CLS Risk} | {Lazy Load} |
```
or
```
| {src} | {alt} | {format} | {w/h attrs} | {loading} | {srcset} |
```

**Alt status classification:**
- Cell contains `✅` → `alt_status = 'good'`
- Cell contains `⚠️` → `alt_status = 'weak'`
- Cell contains `❌` or empty → `alt_status = 'missing'`
- If same alt text appears on multiple images → `alt_status = 'duplicate'`

**Format classification:** Parse text value → store as-is (PNG, SVG, WebP, AVIF).

**Boolean fields:** `❌` = FALSE, `✅` = TRUE, absent cell = NULL.

---

### Step 8: Raw Data Blobs

**Source:** All raw report files — fenced code blocks.

**Pattern:** Any ` ``` ` or `~~~` block preceded by a heading or bold label.

```markdown
### 1. HTTP Response Headers — Root Domain
```text
curl -I https://...
HTTP/2 307
...
```
```

**Extract:**
- `label` = preceding heading text (e.g. `"HTTP Response Headers — Root Domain"`)
- `source_command` = first line if it starts with `curl`, `grep`, or Python/bash comment
- `content` = full code block content
- `data_type` = inferred from content:
  - Starts with `HTTP/` → `"http_headers"`
  - Contains `<?xml` → `"xml"`
  - Contains `{` / `[` as first char → `"json"`
  - Python code → `"python"`
  - Shell commands → `"bash_output"`
  - Otherwise → `"text"`

**Limit:** Only store blobs from raw files (not summary files) to avoid redundancy.

---

## Processing Pipeline Pseudocode

```python
def process_report_session(date_folder: str):
    date = parse_date(date_folder)  # "2026-03-13" → date object

    # 1. Create or update session
    session = upsert_report_session(
        session_date=date,
        **parse_session_header(f"reports/{date_folder}/claude-seo-feature-results-{date}.md")
    )

    # 2. Process each report type
    raw_dir = f"reports/{date_folder}/raw/"
    for type_key, file_suffix in REPORT_TYPE_REGISTRY.items():
        md_file = find_raw_file(raw_dir, file_suffix, date)
        if not md_file:
            continue

        result = upsert_report_type_result(
            session_id=session.id,
            type_key=type_key,
            **parse_report_type_metadata(md_file)
        )

        # 3. Scorecard items
        for item in parse_scorecard_table(md_file):
            insert_scorecard_item(result_id=result.id, **item)

        # 4. Raw data blobs
        for blob in parse_code_blocks(md_file):
            insert_raw_data_blob(result_id=result.id, **blob)

        # 5. Image audit (only for image reports)
        if type_key == "images":
            for img in parse_image_table(md_file):
                insert_image_audit_item(result_id=result.id, **img)

    # 6. Findings (from audit raw file, deduplicated)
    audit_file = find_raw_file(raw_dir, "seo-audit", date)
    for finding in parse_issue_registry(audit_file):
        upsert_finding(session_id=session.id, **finding)

    # 7. Recommendations (from feature-results summary + plan raw)
    results_file = f"reports/{date_folder}/claude-seo-feature-results-{date}.md"
    plan_file = find_raw_file(raw_dir, "seo-plan", date)
    for rec in parse_recommendations(results_file, plan_file):
        insert_recommendation(session_id=session.id, **rec)

    # 8. Site metadata (from audit raw)
    metadata = parse_site_metadata(audit_file)
    upsert_site_metadata(session_id=session.id, **metadata)
```

---

## Key Queries for Website Display

### Dashboard: All Sessions with Overall Score
```sql
SELECT session_date, site_url, overall_score, collected_at
FROM report_sessions
ORDER BY session_date DESC;
```

### Report Page: All Scores for a Session
```sql
SELECT r.display_name, r.type_key, r.score, r.confidence, r.status
FROM report_type_results r
WHERE r.session_id = $1
ORDER BY r.score ASC NULLS LAST;
```

### Issues View: All Open Critical/High Findings
```sql
SELECT f.issue_id, f.severity, f.category, f.title, f.impact, f.status,
       s.session_date
FROM findings f
JOIN report_sessions s ON f.session_id = s.id
WHERE f.severity IN ('CRITICAL', 'HIGH')
  AND f.status = 'open'
ORDER BY
  CASE f.severity WHEN 'CRITICAL' THEN 1 WHEN 'HIGH' THEN 2 END,
  s.session_date DESC;
```

### Progress Comparison: Score Trend Across Sessions
```sql
SELECT s.session_date, r.type_key, r.display_name, r.score
FROM report_type_results r
JOIN report_sessions s ON r.session_id = s.id
ORDER BY s.session_date ASC, r.type_key;
```

### Roadmap: Pending Actions by Phase
```sql
SELECT phase, timeframe, priority_rank, title, effort_hours_min, effort_hours_max,
       impact_level, status
FROM recommendations
WHERE session_id = $1
  AND status IN ('pending', 'in_progress')
ORDER BY priority_rank NULLS LAST;
```

### Scorecard Breakdown for One Report Type
```sql
SELECT sc.category, sc.score, sc.weight_pct, sc.weighted_score, sc.key_issues
FROM scorecard_items sc
JOIN report_type_results r ON sc.result_id = r.id
WHERE r.session_id = $1
  AND r.type_key = $2
ORDER BY sc.score ASC;
```

---

## Notes & Conventions

- **All scores** are integers 0–100. NULL = not applicable (plan, findings summary).
- **Severity levels:** `CRITICAL > HIGH > MEDIUM > LOW > INFO`
- **Date folder format:** `YYYY-MM-DD` — used as the primary partition key.
- **`issue_id` format:** Letter prefix + number (`C1`, `H3`, `M2`, `L1`) — CRITICAL=C, HIGH=H, MEDIUM=M, LOW=L.
- **Effort hours:** Store as NUMERIC to support ranges. When displaying, format as `"2–3 hrs"` if min ≠ max.
- **Idempotency:** All inserts use `upsert` (INSERT ... ON CONFLICT DO UPDATE) keyed on `(session_id, type_key)` or `(session_id, issue_id)` to allow re-processing the same date folder safely.
- **Report types without scores** (`plan`, `findings`, `experience`) still get a `report_type_results` row — `score` is stored as NULL.
- **Multi-score reports** (e.g. Content has E-E-A-T score + Citation Readiness score): primary score goes in `score`, secondary in `secondary_score` + `secondary_score_label`.
