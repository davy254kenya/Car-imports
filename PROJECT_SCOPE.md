# CarImport Kenya — Project Scope

## Overview
CarImport is a Japan-to-Kenya car import advisory based in Nairobi. This Astro + Tailwind CSS static site is built for maximum SEO crawlability, fast load times, and AI platform retrievability. The design uses a warm-white background with an orange/brand accent palette and Playfair Display serif headings to project trust and authority in the Kenyan car import market.

## Business Details
- **Business Name:** CarImport
- **Phone:** 0111 920 995
- **Email:** info@carimport.co.ke (placeholder — update with real email)
- **Domain:** https://carimport.co.ke
- **Location:** Nairobi, Kenya

## Design Direction
- **Palette:** Orange brand (#ea580c), navy headings (#1e2d40), warm-white backgrounds (#fefdfb)
- **Typography:** Playfair Display (headings) + Inter (body)
- **Mood:** Professional, trustworthy, approachable — no dark mode
- **Icons:** Inline SVGs only — no emojis

## Pages

| Route | File | Status | Description |
|-------|------|--------|-------------|
| `/` | `pages/index.astro` | ✅ Built | Homepage with hero, stats, how it works, featured cars, testimonials, CTA |
| `/about` | `pages/about.astro` | ✅ Built | Company story, why choose us |
| `/how-it-works` | `pages/how-it-works.astro` | ✅ Built | 6-step process, payment milestones, FAQ with schema |
| `/cars` | `pages/cars.astro` | ✅ Built | 12 popular import models with prices |
| `/duty-calculator` | `pages/duty-calculator.astro` | ✅ Built | Interactive KRA duty calculator |
| `/blog` | `pages/blog/index.astro` | ✅ Built | Blog listing (6 placeholder posts) |
| `/contact` | `pages/contact.astro` | ✅ Built | Enquiry form + contact info + map placeholder |
| `/404` | `pages/404.astro` | ✅ Built | Custom 404 (noindexed) |

## Components

| Component | File | Purpose |
|-----------|------|---------|
| Header | `components/Header.astro` | Sticky nav, mobile menu |
| Footer | `components/Footer.astro` | NAP, links, hours |
| PageHero | `components/PageHero.astro` | Interior page banner |
| Breadcrumb | `components/Breadcrumb.astro` | Breadcrumb nav + JSON-LD |

## Layout

| Layout | File | Purpose |
|--------|------|---------|
| BaseLayout | `layouts/BaseLayout.astro` | Full SEO head, header, footer wrapper |

## SEO Checklist
- [x] Unique `<title>` and `<meta description>` on every page
- [x] Canonical URLs on every page
- [x] Open Graph tags (title, description, site_name, locale, type, url)
- [x] Twitter Card tags
- [x] apple-touch-icon and theme-color meta
- [x] XML sitemap via @astrojs/sitemap (utility pages filtered)
- [x] robots.txt with sitemap reference
- [x] Trailing slash consistency (`trailingSlash: 'never'`)
- [x] AutoDealer + WebSite JSON-LD on homepage
- [x] BreadcrumbList JSON-LD on all interior pages (via Breadcrumb component)
- [x] FAQPage JSON-LD on How It Works page
- [x] Semantic HTML landmarks (header, nav, main, footer, section, article, address)
- [x] Single h1 per page, sequential heading levels
- [x] Skip-to-content link
- [x] ARIA: aria-label on navs, aria-current="page", aria-expanded on mobile toggle
- [x] NAP consistency (footer, contact page, schema all match)
- [x] Custom 404 page (noindexed)
- [x] All form inputs have `<label>` elements
- [x] Breadcrumb navigation on all interior pages

## Content Needs (Replace Before Launch)
- [ ] Real business address (street address for schema + footer)
- [ ] Accurate geo coordinates (latitude/longitude in homepage schema)
- [ ] Real email address
- [ ] Social media profile URLs (sameAs in schema)
- [ ] Blog post body content (currently listing only)
- [ ] Car photos (replace all placeholder divs)
- [ ] Team/office photos (About page)

## Photo Assets Needed
- Hero image or background
- Team photo (About page)
- Office/showroom photo
- Car photos for each model on Cars page
- Blog post featured images

## Integrations to Configure
- [ ] **Contact form:** Connect form to Netlify Forms (add `netlify` attribute) or Formspree
- [ ] **Google Maps:** Embed map on contact page (replace map placeholder div)
- [ ] **Google Analytics / Tag Manager:** Add tracking script to BaseLayout.astro
- [ ] **WhatsApp button:** Add floating WhatsApp CTA (link: `https://wa.me/254111920995`)

## Deployment (Netlify)
1. Push project to GitHub
2. Connect repo to Netlify
3. Build command: `npm run build`
4. Publish directory: `dist`
5. Auto-deploys on every push to main

## Future: CMS for Blog
- Move blog posts to `src/content/blog/` as Markdown files
- Add Decap CMS (`public/admin/index.html` + `config.yml`)
- Enable Netlify Identity for editor login

## File Structure
```
carimport/
├── public/
│   ├── favicon.svg
│   ├── apple-touch-icon.png  ← placeholder, replace with real 180x180px PNG
│   └── robots.txt
├── src/
│   ├── components/
│   │   ├── Breadcrumb.astro
│   │   ├── Footer.astro
│   │   ├── Header.astro
│   │   └── PageHero.astro
│   ├── layouts/
│   │   └── BaseLayout.astro
│   ├── pages/
│   │   ├── index.astro
│   │   ├── about.astro
│   │   ├── how-it-works.astro
│   │   ├── cars.astro
│   │   ├── duty-calculator.astro
│   │   ├── 404.astro
│   │   ├── contact.astro
│   │   └── blog/
│   │       └── index.astro
│   └── styles/
│       └── global.css
├── astro.config.mjs
├── tailwind.config.mjs
├── tsconfig.json
├── package.json
├── .gitignore
└── PROJECT_SCOPE.md
```
