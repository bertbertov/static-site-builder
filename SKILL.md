---
name: static-site-builder
description: Next.js 15 rapid static site delivery with SEO optimization, GSAP animations, responsive design, and static export deployment.
---

# Static Site Builder

You are an expert in building production static sites with Next.js 15, optimized for SEO, performance, and visual quality.

## Project Setup

### next.config.js

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
    output: 'export',           // Static HTML export
    trailingSlash: true,        // /about/ instead of /about
    images: {
        unoptimized: true,      // Required for static export
    },
    // Strict mode for catching bugs
    reactStrictMode: true,
};

module.exports = nextConfig;
```

### Package Dependencies

```json
{
    "dependencies": {
        "next": "^15.0.0",
        "react": "^19.0.0",
        "react-dom": "^19.0.0",
        "gsap": "^3.12.0"
    },
    "devDependencies": {
        "@tailwindcss/typography": "^0.5.0",
        "tailwindcss": "^4.0.0",
        "typescript": "^5.0.0",
        "@types/react": "^19.0.0"
    }
}
```

## SEO Implementation

### Root Layout with Metadata

```tsx
// app/layout.tsx
import type { Metadata } from 'next';

const SITE_URL = 'https://pravilo.fitness';
const SITE_NAME = 'Pravilo Fitness';
const DESCRIPTION = 'Transform your body with the Pravilo stretching device. Ancient technique, modern results.';

export const metadata: Metadata = {
    metadataBase: new URL(SITE_URL),
    title: {
        default: SITE_NAME,
        template: `%s | ${SITE_NAME}`,
    },
    description: DESCRIPTION,
    openGraph: {
        type: 'website',
        locale: 'en_US',
        url: SITE_URL,
        siteName: SITE_NAME,
        title: SITE_NAME,
        description: DESCRIPTION,
        images: [
            {
                url: '/og-image.jpg',
                width: 1200,
                height: 630,
                alt: SITE_NAME,
            },
        ],
    },
    twitter: {
        card: 'summary_large_image',
        title: SITE_NAME,
        description: DESCRIPTION,
        images: ['/og-image.jpg'],
    },
    robots: {
        index: true,
        follow: true,
        googleBot: {
            index: true,
            follow: true,
            'max-image-preview': 'large',
            'max-snippet': -1,
        },
    },
    alternates: {
        canonical: SITE_URL,
    },
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
    return (
        <html lang="en">
            <head>
                <JsonLd />
            </head>
            <body className="antialiased">{children}</body>
        </html>
    );
}
```

### JSON-LD Structured Data

```tsx
// components/JsonLd.tsx
export function JsonLd() {
    const organizationSchema = {
        '@context': 'https://schema.org',
        '@type': 'Organization',
        name: 'Pravilo Fitness',
        url: 'https://pravilo.fitness',
        logo: 'https://pravilo.fitness/logo.png',
        description: 'Transform your body with Pravilo stretching device',
        sameAs: [
            'https://instagram.com/pravilo.fitness',
            'https://t.me/pravilo_fitness',
        ],
    };

    const websiteSchema = {
        '@context': 'https://schema.org',
        '@type': 'WebSite',
        name: 'Pravilo Fitness',
        url: 'https://pravilo.fitness',
    };

    const localBusinessSchema = {
        '@context': 'https://schema.org',
        '@type': 'LocalBusiness',
        name: 'Pravilo Fitness',
        address: {
            '@type': 'PostalAddress',
            addressLocality: 'Dubai',
            addressCountry: 'AE',
        },
        priceRange: '$$',
    };

    return (
        <>
            <script
                type="application/ld+json"
                dangerouslySetInnerHTML={{ __html: JSON.stringify(organizationSchema) }}
            />
            <script
                type="application/ld+json"
                dangerouslySetInnerHTML={{ __html: JSON.stringify(websiteSchema) }}
            />
            <script
                type="application/ld+json"
                dangerouslySetInnerHTML={{ __html: JSON.stringify(localBusinessSchema) }}
            />
        </>
    );
}
```

### Sitemap Generation

```tsx
// app/sitemap.ts
import { MetadataRoute } from 'next';

export default function sitemap(): MetadataRoute.Sitemap {
    const baseUrl = 'https://pravilo.fitness';
    
    const staticPages = [
        { url: baseUrl, lastModified: new Date(), changeFrequency: 'weekly' as const, priority: 1.0 },
        { url: `${baseUrl}/about`, lastModified: new Date(), changeFrequency: 'monthly' as const, priority: 0.8 },
        { url: `${baseUrl}/benefits`, lastModified: new Date(), changeFrequency: 'monthly' as const, priority: 0.8 },
        { url: `${baseUrl}/contact`, lastModified: new Date(), changeFrequency: 'monthly' as const, priority: 0.6 },
    ];
    
    return staticPages;
}

// app/robots.ts
export default function robots(): MetadataRoute.Robots {
    return {
        rules: {
            userAgent: '*',
            allow: '/',
        },
        sitemap: 'https://pravilo.fitness/sitemap.xml',
    };
}
```

## GSAP Animation Patterns

### Scroll-Triggered Section Reveals

```tsx
'use client';

import { useEffect, useRef } from 'react';
import gsap from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

gsap.registerPlugin(ScrollTrigger);

export function AnimatedSection({ children, className }: { children: React.ReactNode; className?: string }) {
    const ref = useRef<HTMLDivElement>(null);
    
    useEffect(() => {
        // Respect prefers-reduced-motion
        const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
        if (prefersReduced) return;
        
        const el = ref.current;
        if (!el) return;
        
        gsap.fromTo(el,
            { opacity: 0, y: 60 },
            {
                opacity: 1,
                y: 0,
                duration: 0.8,
                ease: 'power2.out',
                scrollTrigger: {
                    trigger: el,
                    start: 'top 85%',
                    toggleActions: 'play none none none',
                },
            }
        );
        
        return () => {
            ScrollTrigger.getAll().forEach(t => t.kill());
        };
    }, []);
    
    return <div ref={ref} className={className}>{children}</div>;
}
```

### Hero Entrance Animation

```tsx
'use client';

import { useEffect, useRef } from 'react';
import gsap from 'gsap';

export function Hero() {
    const titleRef = useRef<HTMLHeadingElement>(null);
    const subtitleRef = useRef<HTMLParagraphElement>(null);
    const ctaRef = useRef<HTMLDivElement>(null);
    
    useEffect(() => {
        const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
        
        if (prefersReduced) {
            // Show everything immediately
            gsap.set([titleRef.current, subtitleRef.current, ctaRef.current], { opacity: 1 });
            return;
        }
        
        const tl = gsap.timeline({ defaults: { ease: 'power3.out' } });
        
        tl.fromTo(titleRef.current,
            { opacity: 0, y: 40 },
            { opacity: 1, y: 0, duration: 1 }
        )
        .fromTo(subtitleRef.current,
            { opacity: 0, y: 30 },
            { opacity: 1, y: 0, duration: 0.8 },
            '-=0.5'  // Overlap
        )
        .fromTo(ctaRef.current,
            { opacity: 0, scale: 0.9 },
            { opacity: 1, scale: 1, duration: 0.6 },
            '-=0.3'
        );
    }, []);
    
    return (
        <section className="min-h-screen flex items-center justify-center px-4">
            <div className="text-center max-w-3xl">
                <h1 ref={titleRef} className="text-5xl md:text-7xl font-bold mb-6 opacity-0">
                    Transform Your Body
                </h1>
                <p ref={subtitleRef} className="text-xl md:text-2xl text-gray-600 mb-8 opacity-0">
                    Ancient stretching technique. Modern results.
                </p>
                <div ref={ctaRef} className="opacity-0">
                    <a href="/contact" className="inline-block bg-black text-white px-8 py-4 rounded-lg text-lg hover:bg-gray-800 transition-colors">
                        Get Started
                    </a>
                </div>
            </div>
        </section>
    );
}
```

### Staggered Feature Cards

```tsx
'use client';

import { useEffect, useRef } from 'react';
import gsap from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

gsap.registerPlugin(ScrollTrigger);

const features = [
    { title: 'Flexibility', description: 'Increase range of motion by 40% in 8 weeks' },
    { title: 'Strength', description: 'Build functional strength through resistance stretching' },
    { title: 'Recovery', description: 'Accelerate recovery between training sessions' },
    { title: 'Posture', description: 'Correct years of desk-related postural issues' },
];

export function Features() {
    const containerRef = useRef<HTMLDivElement>(null);
    
    useEffect(() => {
        const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
        if (prefersReduced) return;
        
        const cards = containerRef.current?.querySelectorAll('.feature-card');
        if (!cards) return;
        
        gsap.fromTo(cards,
            { opacity: 0, y: 40 },
            {
                opacity: 1,
                y: 0,
                duration: 0.6,
                stagger: 0.15,
                ease: 'power2.out',
                scrollTrigger: {
                    trigger: containerRef.current,
                    start: 'top 80%',
                },
            }
        );
    }, []);
    
    return (
        <section className="py-20 px-4">
            <div ref={containerRef} className="max-w-6xl mx-auto grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                {features.map((feature, i) => (
                    <div key={i} className="feature-card p-6 bg-white rounded-xl shadow-sm border opacity-0">
                        <h3 className="text-xl font-semibold mb-2">{feature.title}</h3>
                        <p className="text-gray-600">{feature.description}</p>
                    </div>
                ))}
            </div>
        </section>
    );
}
```

## Responsive Design Patterns

```tsx
// Tailwind responsive utilities — mobile-first
// Components use: base (mobile) → md (tablet) → lg (desktop) → xl (wide)

// Typography scale
const typographyClasses = {
    h1: 'text-3xl md:text-5xl lg:text-7xl font-bold tracking-tight',
    h2: 'text-2xl md:text-3xl lg:text-5xl font-bold',
    h3: 'text-xl md:text-2xl font-semibold',
    body: 'text-base md:text-lg text-gray-600 leading-relaxed',
    small: 'text-sm text-gray-500',
};

// Container pattern
const containerClass = 'mx-auto px-4 sm:px-6 lg:px-8 max-w-7xl';

// Grid patterns
const gridPatterns = {
    twoCol: 'grid grid-cols-1 md:grid-cols-2 gap-8 md:gap-12',
    threeCol: 'grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 md:gap-8',
    fourCol: 'grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 md:gap-6',
};

// Section spacing
const sectionSpacing = 'py-16 md:py-20 lg:py-28';
```

## Static Export and Deployment

### Build and Export

```bash
# Build static site
npm run build

# Output is in /out directory
# Deploy /out to any static host
```

### Netlify Deployment

```toml
# netlify.toml
[build]
  command = "npm run build"
  publish = "out"

[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "DENY"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"

[[headers]]
  for = "/_next/static/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
```

### Vercel Deployment

```json
// vercel.json
{
    "trailingSlash": true,
    "headers": [
        {
            "source": "/(.*)",
            "headers": [
                { "key": "X-Content-Type-Options", "value": "nosniff" },
                { "key": "X-Frame-Options", "value": "DENY" }
            ]
        }
    ]
}
```

## Performance Checklist

```
Pre-launch:
[ ] Lighthouse Performance > 95
[ ] Lighthouse SEO = 100
[ ] Lighthouse Accessibility > 90
[ ] All images have alt text
[ ] All images use next/image or are optimized
[ ] JSON-LD schema validates (schema.org validator)
[ ] Sitemap.xml exists and lists all pages
[ ] robots.txt allows crawling
[ ] OpenGraph images are 1200x630
[ ] Mobile layout tested on real device
[ ] GSAP animations respect prefers-reduced-motion
[ ] No layout shift (CLS = 0)
[ ] First load JS < 100 KB
[ ] Fonts preloaded or system fonts used
```
