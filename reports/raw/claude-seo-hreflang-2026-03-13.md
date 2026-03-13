# Hreflang & International SEO Audit — joinswingclub.com
**Date:** 2026-03-13
**Tool:** Manual HTML + HTTP header analysis
**Pages Checked:** /en/, /ja/, /en/blog/how-to-analyze-your-own-golf-swing, sitemap.xml, robots.txt

---

## RAW HREFLANG EXTRACTION

### HTML Head — /en/ Page

```bash
# Command run:
curl -sL https://joinswingclub.com/en/ | python3 -c "
import sys, re
html = sys.stdin.read()
hreflang = re.findall(r'<link[^>]*hreflang=[^>]+>', html, re.IGNORECASE)
print(hreflang)
"

# Result:
[]  # EMPTY — no hreflang tags found
```

### HTTP Response Headers — /en/ Page

```
HTTP/2 308
cache-control: public, max-age=0, must-revalidate
content-type: text/plain
location: /en
strict-transport-security: max-age=63072000
server: Vercel
```

No `Link:` header with `hreflang` relation found in HTTP headers.

### Blog Post Page (/en/blog/how-to-analyze-your-own-golf-swing)

From WebFetch analysis:
> "Language selector indicates English (en) is active; no explicit hreflang tags appear in the provided head content."

### Sitemap.xml — Hreflang Annotations

The sitemap does NOT use `xmlns:xhtml` namespace and contains NO `<xhtml:link rel="alternate" hreflang="...">` annotations.

---

## SITE LANGUAGE STRUCTURE (OBSERVED)

The site clearly implements a bilingual structure:

| Language | URL Pattern | Example |
|---|---|---|
| English | /en/ prefix | https://joinswingclub.com/en/ |
| Japanese | /ja/ prefix | https://joinswingclub.com/ja/ |
| Root redirect | → /en (307) | https://joinswingclub.com/ |

**Confirmed bilingual pages in sitemap:**
- /en/ and /ja/
- /en/mentors and /ja/mentors
- /en/feature/feedback and /ja/feature/feedback
- /en/feature/swings and /ja/feature/swings
- /en/features and /ja/features
- /en/blog and /ja/blog
- /en/about and /ja/about
- /en/contact and /ja/contact
- /en/privacy and /ja/privacy
- /en/terms and /ja/terms
- /en/download and /ja/download

**Language selector:** A flag icon (us.png / flagcdn.com) confirmed in HTML as language switcher.

---

## HREFLANG VALIDATION

### Current Implementation Score: 0/100

**Hreflang tags found:** 0
**Expected hreflang implementations:** ~24 (12 page pairs × 2 languages + x-default)

---

## COMMON HREFLANG ISSUES (checked against best practices)

| Issue | Status |
|---|---|
| Self-referential hreflang present | ❌ MISSING (none implemented) |
| x-default tag present | ❌ MISSING |
| Reciprocal hreflang (both EN→JA and JA→EN) | ❌ MISSING |
| Correct BCP 47 language codes | N/A (no hreflang exists) |
| Consistent URL format (absolute URLs) | N/A |
| Hreflang in sitemap as alternative | ❌ MISSING |
| HTTP header hreflang | ❌ MISSING |

---

## BUSINESS CONTEXT FOR INTERNATIONAL SEO

**Is international SEO relevant for JoinSwingClub?**

YES — the site explicitly serves two markets:
1. **English-speaking golfers** (primarily US/Australia/UK — major golf markets)
2. **Japanese golfers** (Japan is a massive golf market; ~9.8 million golfers)

The absence of hreflang means:
- Google may show Japanese users the English version
- Google may show English users the Japanese version
- Google may see the two versions as duplicate content and consolidate them
- Link equity may not flow correctly between language versions

---

## IMPACT ASSESSMENT

Without hreflang, Google must guess which language version to show:
- Root → 307 to /en/ suggests English preference for unlocalized traffic
- No signal for Japanese market visibility
- Risk of content duplication penalty between /en/ and /ja/ versions
- Japanese blog content (if it exists) may be suppressed in favor of /en/ content

---

## RECOMMENDED HREFLANG IMPLEMENTATION

### Option A: HTML `<head>` Tags (Recommended for Next.js)

Add to each page's `<head>` section:

**For /en/ pages:**
```html
<link rel="alternate" hreflang="en" href="https://joinswingclub.com/en/" />
<link rel="alternate" hreflang="ja" href="https://joinswingclub.com/ja/" />
<link rel="alternate" hreflang="x-default" href="https://joinswingclub.com/en/" />
```

**For /ja/ pages:**
```html
<link rel="alternate" hreflang="en" href="https://joinswingclub.com/en/" />
<link rel="alternate" hreflang="ja" href="https://joinswingclub.com/ja/" />
<link rel="alternate" hreflang="x-default" href="https://joinswingclub.com/en/" />
```

### Option B: Sitemap Annotations

Add `xmlns:xhtml` namespace and alternate links to sitemap:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
        xmlns:xhtml="http://www.w3.org/1999/xhtml">
  <url>
    <loc>https://joinswingclub.com/en/</loc>
    <xhtml:link rel="alternate" hreflang="en" href="https://joinswingclub.com/en/"/>
    <xhtml:link rel="alternate" hreflang="ja" href="https://joinswingclub.com/ja/"/>
    <xhtml:link rel="alternate" hreflang="x-default" href="https://joinswingclub.com/en/"/>
  </url>
  <url>
    <loc>https://joinswingclub.com/ja/</loc>
    <xhtml:link rel="alternate" hreflang="en" href="https://joinswingclub.com/en/"/>
    <xhtml:link rel="alternate" hreflang="ja" href="https://joinswingclub.com/ja/"/>
    <xhtml:link rel="alternate" hreflang="x-default" href="https://joinswingclub.com/en/"/>
  </url>
  <!-- repeat for all URL pairs -->
</urlset>
```

### Implementation in Next.js (App Router)

In `app/[locale]/layout.tsx`:

```tsx
export async function generateMetadata({ params }: { params: { locale: string } }) {
  const { locale } = params;
  const baseUrl = 'https://joinswingclub.com';

  return {
    alternates: {
      canonical: `${baseUrl}/${locale}`,
      languages: {
        'en': `${baseUrl}/en`,
        'ja': `${baseUrl}/ja`,
        'x-default': `${baseUrl}/en`,
      },
    },
  };
}
```

Next.js will automatically render this as `<link rel="alternate" hreflang="..." href="...">` tags.

### Language Code Validation

| Code | Standard | Valid? |
|---|---|---|
| `en` | BCP 47 | ✅ (English, unspecified region) |
| `ja` | BCP 47 | ✅ (Japanese) |
| `x-default` | Google extension | ✅ (fallback/unmatched) |

Optional region-specific variants (not required but useful if targeting specific markets):
- `en-US` (United States)
- `en-GB` (United Kingdom)
- `en-AU` (Australia)

---

## PRIORITY: CRITICAL

With a fully built bilingual site and zero hreflang implementation, this is a missed opportunity that directly impacts:
- Japanese market visibility in Google Japan (google.co.jp)
- Correct language version delivery to users
- Duplicate content treatment between EN and JA versions

Estimated implementation time: 2-4 hours in Next.js App Router via `generateMetadata`.

---
*Data collected: 2026-03-13 via curl regex extraction + WebFetch*
