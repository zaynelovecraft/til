# Migrating from Deprecated `priority` to `preload` + `fetchPriority` in Next.js 16

> Date: 2026-12-09

Starting in Next.js 16 (`v16.0.0`), the `<Image priority />` prop is deprecated in favor of explicit `preload` and `fetchPriority="high"` props so image-loading behavior is unambiguous.

```tsx
import Image from "next/image";

// Before (Next.js 15 and earlier)
<Image
  src={post.cover}
  alt={post.coverAlt}
  width={1600}
  height={840}
  priority
  sizes="(min-width: 768px) 720px, 100vw"
/>

// After (Next.js 16+)
<Image
  src={post.cover}
  alt={post.coverAlt}
  width={1600}
  height={840}
  preload
  fetchPriority="high"
  sizes="(min-width: 768px) 720px, 100vw"
/>
```

### When to use `fetchPriority="high"` without `preload`

If you render two responsive image variants (e.g., separate mobile vs. desktop art direction hidden via CSS media queries), **do not** put `preload` on both—`<link rel="preload">` fires before CSS layout and downloads both images. Use `fetchPriority="high"` with default lazy loading so the browser prioritizes only the active viewport candidate.

### Takeaway

Reserve `preload` + `fetchPriority="high"` for the **single above-the-fold LCP image** per route, and enable `images: { formats: ["image/avif", "image/webp"] }` in `next.config.ts` so the preloaded asset ships as AVIF/WebP instead of uncompressed JPEG.
