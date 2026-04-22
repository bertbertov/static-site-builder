# static-site-builder

Next.js 15 rapid site delivery: SEO optimization, GSAP animations, static export, and deployment to Vercel/Netlify.

## What It Does

- Next.js 15 static site generation with app router
- SEO optimization: structured data (JSON-LD), meta tags, OpenGraph, sitemap.xml, robots.txt
- GSAP scroll-triggered animations with reduced-motion support
- Responsive design with mobile-first approach
- Static export for deployment to any CDN (Vercel, Netlify, Cloudflare Pages)
- Image optimization with next/image and blur placeholders
- Performance: 95+ Lighthouse score out of the box

## Production Example

**pravilo.fitness** — Built from scratch in a single session.

| Metric | Value |
|--------|-------|
| Build time | ~1 session (concept to deployed) |
| Lighthouse Performance | 98 |
| Lighthouse SEO | 100 |
| Lighthouse Accessibility | 95 |
| Bundle size | <100 KB first load |
| Hosting | Static export (Netlify) |

## Architecture

```
Next.js 15 (App Router)
    |
    ├── app/
    |   ├── layout.tsx (root layout + metadata)
    |   ├── page.tsx (homepage)
    |   ├── about/page.tsx
    |   └── [...slug]/page.tsx (dynamic pages)
    |
    ├── components/
    |   ├── Hero.tsx (GSAP entrance animations)
    |   ├── Features.tsx (scroll-triggered reveals)
    |   ├── Testimonials.tsx (carousel)
    |   └── CTA.tsx (conversion section)
    |
    ├── lib/
    |   ├── metadata.ts (SEO helpers)
    |   └── schema.ts (JSON-LD generators)
    |
    ├── public/
    |   ├── sitemap.xml
    |   ├── robots.txt
    |   └── images/ (optimized)
    |
    └── next.config.js
        └── output: 'export' (static)
```

## Tech Stack

- **Framework**: Next.js 15 (App Router, React 19)
- **Styling**: Tailwind CSS 4
- **Animations**: GSAP 3 + ScrollTrigger
- **SEO**: next-sitemap, custom JSON-LD
- **Deployment**: Static export → Netlify / Vercel
- **Images**: next/image with static optimization

## Installation

```bash
claude skill install bertbertov/static-site-builder
```

## Key Lessons Learned

1. **Static export is underrated**: For marketing sites, you don't need a server. `output: 'export'` gives you pure HTML/CSS/JS that runs anywhere.
2. **GSAP + ScrollTrigger is the animation sweet spot**: CSS animations are limited, Framer Motion adds bundle weight. GSAP is battle-tested and performant.
3. **JSON-LD schema markup matters for SEO**: Google uses it for rich results. Adding Organization, WebSite, and LocalBusiness schemas takes 10 minutes and improves visibility.
4. **Mobile-first responsive design prevents 90% of layout bugs**: Start with mobile layout, add complexity at breakpoints. Not the other way around.
5. **Lighthouse 95+ is achievable with defaults**: Next.js + Tailwind + proper image handling gets you there without exotic optimizations.

## Related Skills

- [telegram-bot-framework](https://github.com/bertbertov/telegram-bot-framework) — Another frontend for services
- [vps-production-ops](https://github.com/bertbertov/vps-production-ops) — Where static sites can be served from

## Author

**Albert Kamalov** — [LinkedIn](https://linkedin.com/in/albertkamalov) | [GitHub](https://github.com/bertbertov)
