# Performance, Core Web Vitals & Pre-Submission QA Report

**Project:** Cavin's A2 Milk Digital Marketing Project (Chennai)  
**Live Website:**   https://share.gemini.google/DqxQKSoLzUa2
**Author:** Vijayakumar Karthikeyan  
**Stack:** WordPress, Elementor, LiteSpeed Cache, Rank Math SEO, WPForms, GA4, Google Search Console (InfinityFree hosting)

---

## 1. Core Web Vitals Benchmarks & Tracking Matrix

Use Google PageSpeed Insights (Mobile & Desktop) to log the final measured values before submission and attach screenshots inside `screenshots/`.

| Metric | Google "Good" Threshold | Primary Factor on Site | Audit Focus / Optimization | Status |
|---|---|---|---|---|
| **LCP (Largest Contentful Paint)** | Under 2.5 s | Hero banner / product image & hosting TTFB | Compress images to WebP, preload hero image, enable LiteSpeed page cache | Ready to capture screenshot |
| **INP (Interaction to Next Paint)** | Under 200 ms | Elementor JS, WhatsApp CTA & plugins | Defer non-critical JS, remove unused plugins, minimize animations | Ready to capture screenshot |
| **CLS (Cumulative Layout Shift)** | Under 0.1 | Images/fonts without fixed dimensions | Set explicit width/height on images, preload fonts cleanly | Ready to capture screenshot |
| **Performance Score (Mobile)** | 90+ (Target) | Render-blocking CSS/JS & server response | Combine/minify CSS where safe in LiteSpeed Cache | Ready to capture screenshot |
| **Accessibility & Best Practices** | 90+ (Target) | Heading hierarchy, contrast, alt text | Add descriptive alt text on product visuals, check mobile tap targets | Ready to capture screenshot |

> *Note:* Because the site runs on free shared hosting (InfinityFree), Time to First Byte (TTFB) may fluctuate between runs; document both cached and uncached observations when sharing results.

---

## 2. LiteSpeed Cache & WordPress Optimization Checklist

* **Page Caching:** Enabled via LiteSpeed Cache to reduce repeat server load.
* **Image Optimization:** Serve resized product photos in WebP/compressed JPEG format with lazy loading enabled for below-the-fold images (keep the above-the-fold hero image excluded from lazy load).
* **CSS / JS Delivery:** Enable minification, disable unused Elementor features, and test the WhatsApp click-to-chat button and WPForms after any caching toggle.
* **Hosting & HTTPS:** Confirm valid SSL certificate with no mixed-content warnings across images or buttons.
* **Mobile Responsiveness:** Verify header, menu, product cards, and WhatsApp order CTA display cleanly on Android mobile screens without horizontal scrolling.

---

## 3. Pre-Submission Live Site QA & Fix Log

Issues identified during the live review of `https://cavinmilk.lovestoblog.com/`:

| Priority | Page / Area | Issue Identified | Action Required | Status |
|---|---|---|---|---|
| High | Post / Page Copy | Placeholder heading text (`"This is a titiiii"`) visible | Replace with final Cavin's A2 Milk headline or remove draft post | Open |
| High | Product Information | Nutrient copy needs cleanup/verification | Update nutrition copy to match verified Cavin's A2 Milk pack details | Open |
| High | Ordering Funnel | Ordering CTA alignment | Ensure every primary button consistently opens the intended WhatsApp click-to-chat flow | Open |
| Medium | Global Footer | Default WordPress footer still active | Replace with branded footer (Cavin's A2 Milk project note, navigation links, contact/disclaimer) | Open |
| Medium | Marketing Claims | Health/product claims calibration | Keep A2 milk benefits factual, conservative, and compliant with dairy advertising norms | Open |
| High | Tracking & Indexing | Analytics & SEO verification | Confirm Google Search Console ownership, Rank Math sitemap submission, and live GA4 event firing | Open |
