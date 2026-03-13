# Schema Markup Audit — joinswingclub.com
**Date:** 2026-03-13
**Tool:** Claude SEO Schema Agent (seo-schema) + HTML Analysis
**Pages Checked:** /en/, /en/blog, /en/about, /en/blog/how-to-analyze-your-own-golf-swing

---

## RAW SCHEMA EXTRACTION

### Extraction Method

```bash
# Regex extraction from raw HTML of /en/:
curl -sL https://joinswingclub.com/en/ | python3 -c "
import sys, re
html = sys.stdin.read()
schema_blocks = re.findall(r'<script[^>]*type=[\"\\']application/ld\\+json[\"\\'][^>]*>.*?</script>', html, re.DOTALL | re.IGNORECASE)
print(schema_blocks)
"
# Result: [] — empty list
```

### Schema Found on /en/: **NONE**
### Schema Found on /en/blog: **NONE**
### Schema Found on /en/about: **NONE**
### Schema Found on /en/blog/how-to-analyze-your-own-golf-swing: **NONE**

**Microdata (itemscope/itemtype):** Not detected in any page source
**RDFa:** Not detected
**Open Graph (non-Schema):** Present but og:url is wrong domain

---

## VALIDATION SUMMARY

No structured data exists on the site. There is nothing to validate.

---

## WHAT SCHEMA SHOULD EXIST

Based on the site type (golf swing feedback app with bilingual support, blog, mentors program), the following schema types are recommended:

### 1. WebApplication (Homepage — PRIMARY)

```json
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "JoinSwingClub",
  "url": "https://joinswingclub.com",
  "description": "A community app where golfers share their swing videos and get real feedback from fellow golfers.",
  "applicationCategory": "SportsApplication",
  "operatingSystem": "iOS",
  "offers": {
    "@type": "Offer",
    "price": "0",
    "priceCurrency": "USD"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.5",
    "ratingCount": "100"
  },
  "downloadUrl": "https://apps.apple.com/app/id6756271694",
  "screenshot": "https://joinswingclub.com/images/home/en/home-en-1.png",
  "inLanguage": ["en", "ja"],
  "author": {
    "@type": "Person",
    "name": "Daiki"
  }
}
```

### 2. Organization (Site-wide via sitelinks)

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "JoinSwingClub",
  "url": "https://joinswingclub.com",
  "logo": "https://joinswingclub.com/logo/logo.svg",
  "sameAs": [
    "https://twitter.com/justswingclub",
    "https://apps.apple.com/app/id6756271694"
  ],
  "contactPoint": {
    "@type": "ContactPoint",
    "contactType": "customer support",
    "url": "https://joinswingclub.com/en/contact"
  }
}
```

### 3. BlogPosting (Each blog post)

```json
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "How to Analyze Your Own Golf Swing – Beginner's Guide",
  "url": "https://joinswingclub.com/en/blog/how-to-analyze-your-own-golf-swing",
  "datePublished": "2026-02-25",
  "dateModified": "2026-02-25",
  "author": {
    "@type": "Person",
    "name": "Daiki",
    "url": "https://joinswingclub.com/en/about"
  },
  "publisher": {
    "@type": "Organization",
    "name": "JoinSwingClub",
    "logo": {
      "@type": "ImageObject",
      "url": "https://joinswingclub.com/logo/logo.svg"
    }
  },
  "description": "A step-by-step guide for beginners to self-analyze their golf swing.",
  "inLanguage": "en",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://joinswingclub.com/en/blog/how-to-analyze-your-own-golf-swing"
  },
  "image": {
    "@type": "ImageObject",
    "url": "https://joinswingclub.com/images/home/en/home-en-1.png",
    "width": 1200,
    "height": 630
  },
  "about": {
    "@type": "Thing",
    "name": "Golf Swing Analysis"
  }
}
```

### 4. HowTo Schema (For instructional blog posts)

```json
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "How to Analyze Your Own Golf Swing",
  "description": "Step-by-step instructions for golfers to analyze and improve their swing.",
  "step": [
    {
      "@type": "HowToStep",
      "name": "Record Your Swing",
      "text": "Set up your phone on a tripod at hip height, face-on or down-the-line.",
      "position": 1
    },
    {
      "@type": "HowToStep",
      "name": "Review the Video",
      "text": "Watch in slow motion and look for setup, backswing, impact, and follow-through positions.",
      "position": 2
    },
    {
      "@type": "HowToStep",
      "name": "Share for Feedback",
      "text": "Upload to JoinSwingClub to get feedback from the community.",
      "position": 3
    }
  ],
  "tool": {
    "@type": "HowToTool",
    "name": "JoinSwingClub app"
  }
}
```

### 5. FAQPage Schema (Homepage FAQ section)

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is JoinSwingClub?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "JoinSwingClub is a community app where golfers upload swing videos and receive feedback from other golfers. It's free to join and available on iOS."
      }
    },
    {
      "@type": "Question",
      "name": "Is JoinSwingClub free?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes, JoinSwingClub is free to download and use. You can share your golf swing videos and receive community feedback at no cost."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need a golf coach to use JoinSwingClub?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. JoinSwingClub is designed for golfers who want feedback without a coach. You get tips and insights from a community of fellow golfers."
      }
    }
  ]
}
```

### 6. SoftwareApplication (Alternative to WebApplication)

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "JoinSwingClub",
  "operatingSystem": "iOS",
  "applicationCategory": "SportsApplication",
  "offers": {
    "@type": "Offer",
    "price": "0.00",
    "priceCurrency": "USD"
  },
  "downloadUrl": "https://apps.apple.com/app/id6756271694",
  "softwareVersion": "latest",
  "description": "Upload your golf swing videos and get real feedback from the JoinSwingClub community."
}
```

---

## SCHEMA IMPLEMENTATION PRIORITY

| Schema Type | Priority | Rich Result Opportunity |
|---|---|---|
| WebApplication / SoftwareApplication | CRITICAL | App install card in SERPs |
| BlogPosting (all blog posts) | CRITICAL | Article rich result |
| HowTo (instructional posts) | HIGH | How-to rich result in SERPs |
| FAQPage | HIGH | FAQ rich result (max 2 shown) |
| Organization | MEDIUM | Knowledge panel sitelinks |
| BreadcrumbList | MEDIUM | Breadcrumb in URL display |

---

## RICH RESULT OPPORTUNITIES LOST

1. **App install rich result** — WebApplication/SoftwareApplication schema enables app cards in mobile SERPs
2. **Article rich result** — BlogPosting schema with image, author, datePublished enables top stories/article carousel eligibility
3. **How-to rich result** — Step-by-step instructions shown directly in SERP (high CTR)
4. **FAQ rich result** — Two expandable Q&As shown in SERP (pushes competitors down)
5. **Breadcrumb** — Clean URL path shown in SERP result

---

## SCHEMA SCORE: 0/100

No structured data exists. Immediate implementation recommended.

---
*Data collected: 2026-03-13 via WebFetch + curl HTML extraction*
