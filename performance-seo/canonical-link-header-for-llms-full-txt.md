# Fixing "Duplicate without user-selected canonical" on `/llms-full.txt`

> Date: 2026-12-09

Plain-text endpoints like `/llms.txt` and `/llms-full.txt` cannot include an HTML `<link rel="canonical">` tag. If `/llms-full.txt` simply re-exports `/llms.txt`, Google Search Console flags it as **Duplicate without user-selected canonical**.

Two changes fix it cleanly in a Next.js App Router Route Handler:

1. Keep `/llms.txt` concise and serve genuinely expanded structured content on `/llms-full.txt`.
2. Return an explicit RFC 8288 HTTP `Link` canonical header on both routes.

```ts
// app/llms-full.txt/route.ts
export const dynamic = "force-static";

export function GET() {
  const body = buildExpandedMarkdownIndex();

  return new Response(body, {
    headers: {
      "Content-Type": "text/plain; charset=utf-8",
      "Cache-Control": "public, max-age=3600, s-maxage=3600",
      Link: `<https://www.zaynelovecraft.com/llms-full.txt>; rel="canonical"`,
    },
  });
}
```

Verify the header directly from the terminal after deployment:

```bash
curl -sI https://www.zaynelovecraft.com/llms-full.txt | grep -i '^link:'
# link: <https://www.zaynelovecraft.com/llms-full.txt>; rel="canonical"
```

### Takeaway

Any non-HTML route Googlebot can crawl (`.txt`, `.pdf`, feeds) supports canonicalization via the HTTP `Link: <url>; rel="canonical"` response header—never leave `/llms-full.txt` as a byte-for-byte duplicate of `/llms.txt`.
