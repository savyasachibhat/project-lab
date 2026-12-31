# Performance Optimization Case Study

A 10,000-row employee directory rendered two ways (`/unoptimized` vs `/optimized`) to demonstrate
Angular performance techniques — virtual scrolling, `OnPush` change detection, `trackBy`, and
precomputed formatting instead of per-render pipes. The optimized view's own on-page render timer
shows ~9ms for the full dataset. A later pass added SSR/SEO, security headers, a PWA service
worker, and Sentry monitoring, with real recorded Lighthouse scores (Performance 59→78,
LCP 2.0s→0.7s).

**Stack:** Angular, SSR, PWA service worker

**Repo:** https://github.com/savyasachibhat/ui-performance-optimization

![screenshot](screenshot.png)
