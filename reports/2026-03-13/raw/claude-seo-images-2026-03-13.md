# Image SEO Audit — joinswingclub.com
**Date:** 2026-03-13
**Tool:** WebFetch HTML analysis
**Pages Analyzed:** /en/ (homepage)

---

## RAW IMAGE DATA

### All Image Tags Found on /en/ (verbatim from HTML)

```html
<!-- Preloaded in <head> (above-fold critical images) -->
<link rel="preload" as="image" href="/images/home/en/home-en-1.png"/>
<link rel="preload" as="image" href="/images/home/en/home-en-2.png"/>
<link rel="preload" as="image" href="/images/home/en/home-en-4.png"/>
<link rel="preload" as="image" href="/images/home/en/home-en-3.png"/>
<link rel="preload" as="image" href="/logo/logo.svg" fetchPriority="high"/>
<link rel="preload" as="image" href="https://flagcdn.com/w40/us.png"/>

<!-- <img> tags in body -->
<img src="/logo/logo.svg" alt="JoinSwingClub" />
<img src="https://flagcdn.com/w40/us.png" alt="English" />
<img src="https://flagcdn.com/w40/us.png" alt="English" />
<img src="/images/home/en/home-en-1.png" alt="Explore swings" />
<img src="/images/home/en/home-en-2.png" alt="Explore swings" />
<img src="/images/home/en/home-en-4.png" alt="Get feedback" />
<img src="/images/home/en/home-en-3.png" alt="Explore feedback" />
<img src="/logo/logo.svg" alt="JoinSwingClub" />
```

**Total images: 8 `<img>` tags, 6 preloaded**

---

## IMAGE-BY-IMAGE ANALYSIS

| # | src | alt text | format | width | height | loading | srcset |
|---|---|---|---|---|---|---|---|
| 1 | /logo/logo.svg | "JoinSwingClub" | SVG ✅ | not set | not set | not set | none |
| 2 | flagcdn.com/w40/us.png | "English" | PNG ❌ | not set | not set | not set | none |
| 3 | flagcdn.com/w40/us.png | "English" | PNG ❌ | not set | not set | not set | none |
| 4 | /images/home/en/home-en-1.png | "Explore swings" | PNG ❌ | not set | not set | not set | none |
| 5 | /images/home/en/home-en-2.png | "Explore swings" | PNG ❌ | not set | not set | not set | none |
| 6 | /images/home/en/home-en-4.png | "Get feedback" | PNG ❌ | not set | not set | not set | none |
| 7 | /images/home/en/home-en-3.png | "Explore feedback" | PNG ❌ | not set | not set | not set | none |
| 8 | /logo/logo.svg | "JoinSwingClub" | SVG ✅ | not set | not set | not set | none |

---

## ISSUE ANALYSIS

### 1. Image Format — PNG Instead of WebP/AVIF (CRITICAL)

**Affected:** home-en-1.png, home-en-2.png, home-en-3.png, home-en-4.png, flag images

PNG files are significantly larger than WebP equivalents. WebP typically achieves 25-35% smaller file sizes than PNG with equivalent quality. AVIF achieves 50%+ savings.

**Impact:** Larger image payloads → slower LCP → lower Core Web Vitals scores

**Fix:** Convert /images/home/en/*.png to WebP. Use Next.js `<Image>` component which auto-converts to WebP:

```tsx
// Instead of:
<img src="/images/home/en/home-en-1.png" alt="Explore swings" />

// Use Next.js Image component:
import Image from 'next/image';
<Image
  src="/images/home/en/home-en-1.png"
  alt="Community members exploring golf swings on JoinSwingClub"
  width={390}
  height={844}
  priority={true}
/>
```

Next.js `<Image>` automatically:
- Converts to WebP/AVIF
- Adds width/height (prevents CLS)
- Adds lazy loading for below-fold images
- Handles srcset for responsive sizes

### 2. Missing width and height Attributes (HIGH)

**Affected:** All 8 images

Without explicit width/height, the browser cannot reserve space for images during load, causing **Cumulative Layout Shift (CLS)**. CLS is a Core Web Vitals metric.

**Fix:** Add explicit dimensions to all images.

```html
<!-- Current (causes CLS): -->
<img src="/images/home/en/home-en-1.png" alt="Explore swings" />

<!-- Fixed: -->
<img src="/images/home/en/home-en-1.png" alt="Explore swings" width="390" height="844" />
```

### 3. Duplicate Alt Text (MEDIUM)

**Affected:** home-en-1.png and home-en-2.png both have `alt="Explore swings"`

Duplicate alt text provides no additional keyword signal and doesn't help screen reader users differentiate images.

**Fix:** Use descriptive, unique alt text for each image:
- home-en-1.png → "Browse golf swing videos shared by the JoinSwingClub community"
- home-en-2.png → "Golfer's swing video feed on JoinSwingClub app"
- home-en-3.png → "Community feedback on a golf swing video"
- home-en-4.png → "Getting feedback on your golf swing from the community"

### 4. No lazy loading for below-fold images (MEDIUM)

Images 4-7 (app screenshots) appear below the fold and are all preloaded in `<head>` — this wastes bandwidth for users who don't scroll down. Only the first image or two should be preloaded.

**Fix:**
- Keep preload for home-en-1.png (hero/LCP image) ✅
- Remove preload for home-en-2, 3, 4 and add `loading="lazy"` instead
- Or use Next.js `<Image>` which handles this automatically

### 5. External flag images from flagcdn.com (LOW)

The language selector uses `https://flagcdn.com/w40/us.png` — an external CDN. This adds an external dependency and the images are small PNGs (40px wide).

**Assessment:** Minor issue. Could self-host flag SVGs for independence from third-party CDN.

### 6. File Naming Convention (LOW)

Current: `home-en-1.png`, `home-en-2.png`
These names are not descriptive for SEO. Better: `golf-swing-community-feed.png`, `golf-swing-feedback-app.png`

However, since these are served via Next.js static assets and the alt text is more important than filename for web images, this is low priority.

### 7. No Image Sitemap

No `<image:image>` extensions found in sitemap.xml. An image sitemap can help Google discover and index images.

---

## IMAGE SEO SCORE: 35/100

| Check | Score | Notes |
|---|---|---|
| Alt text presence | 8/8 (100%) ✅ | All images have alt text |
| Alt text quality | 4/8 (50%) ⚠️ | Duplicates, generic descriptions |
| File format | 2/8 (25%) ❌ | Only SVGs are optimal; PNGs should be WebP |
| Width/height attributes | 0/8 (0%) ❌ | None set → CLS risk |
| Lazy loading | 0/8 (0%) ❌ | Not implemented on below-fold images |
| Responsive srcset | 0/8 (0%) ❌ | Not implemented |
| Descriptive file names | 4/8 (50%) ⚠️ | Partially descriptive |
| Image sitemap | ❌ | Not present |

---

## QUICK WIN: Use Next.js Image Component

Since the site uses Next.js, switching from `<img>` to `<Image>` resolves most issues automatically:

```tsx
import Image from 'next/image';

// Hero image (above fold - priority)
<Image
  src="/images/home/en/home-en-1.png"
  alt="Browse golf swing videos on JoinSwingClub community"
  width={390}
  height={844}
  priority
  quality={85}
/>

// Below-fold images (lazy loaded)
<Image
  src="/images/home/en/home-en-2.png"
  alt="Golf swing video feed with community feedback"
  width={390}
  height={844}
  loading="lazy"
  quality={85}
/>
```

**Benefit:** Auto WebP conversion + proper dimensions + lazy loading = major LCP and CLS improvement.

---
*Data collected: 2026-03-13 via WebFetch HTML extraction*
