# Slicing RSC Props and Cookie-First Auth for Mobile Lighthouse

> Date: 2026-12-12

Two quiet issues frequently hold back mobile Lighthouse scores in Next.js App Router apps even after fixing fonts and hero images:

1. **Passing full objects across the RSC → `"use client"` boundary** forces Next.js to serialize every property into the inline Flight script tag. Passing a full article or product record into multiple small interactive islands can duplicate 26 KB to 100 KB of HTML per page.
2. **Booting the full client auth SDK on mount for logged-out visitors** ships tens of kilobytes of unused JavaScript and fires unnecessary session requests on every anonymous visit.

```tsx
// Bad: serializes the full server record into two separate client islands
<SummaryToggle post={post} />
<FaqAccordion post={post} />

// Good: pass only the narrow slices each client component actually reads
<SummaryToggle summaryHtml={post.summaryHtml} />
<FaqAccordion items={post.faqs} />
```

For client auth initialization, check whether an auth cookie (or OAuth callback token in the URL) exists before dynamically importing and starting the auth client. Anonymous visitors skip the auth bundle completely while signed-in users hydrate normally.

### Takeaway

Treat every `"use client"` prop like a public API payload and keep root auth providers cookie-gated so logged-out mobile traffic pays zero unused JavaScript.
