# TIL — Today I Learned ⚡

[![CI](https://github.com/zaynelovecraft/til/actions/workflows/ci.yml/badge.svg)](https://github.com/zaynelovecraft/til/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/zaynelovecraft/til)](https://github.com/zaynelovecraft/til/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Website](https://img.shields.io/badge/Blog-zaynelovecraft.com-6366f1)](https://www.zaynelovecraft.com/articles)

Concise, copy-pasteable engineering field notes on **Next.js App Router**, **React 19**, **TypeScript**, **Core Web Vitals**, **MCP servers**, and **macOS tooling** — written down as I hit them in day-to-day engineering. Longer deep dives live at **[zaynelovecraft.com/articles](https://www.zaynelovecraft.com/articles)**.

**19 TILs** across **5 categories**.

---

## Recent Notes

<!-- RECENT-TILS:START -->
- **[Flattening 2D Grids into Typed Arrays (`Uint8Array` / `Uint16Array`) for 60fps UIs](react-typescript/flattening-2d-grids-into-typed-arrays.md)** — `React 19 & TypeScript` · *2026-12-12*
- **[Slicing RSC Props and Cookie-First Auth for Mobile Lighthouse](performance-seo/slicing-rsc-props-and-cookie-first-auth-for-lighthouse.md)** — `Core Web Vitals & Technical SEO` · *2026-12-12*
- **[Fixing "Duplicate without user-selected canonical" on `/llms-full.txt`](performance-seo/canonical-link-header-for-llms-full-txt.md)** — `Core Web Vitals & Technical SEO` · *2026-12-09*
- **[Migrating from Deprecated `priority` to `preload` + `fetchPriority` in Next.js 16](nextjs/nextjs-16-image-preload-replaces-priority.md)** — `Next.js & App Router` · *2026-12-09*
- **[Stopping AI-Generated "Test Slop" with an `AGENTS.md` Testing Contract](ai-mcp/stopping-ai-test-slop-with-agents-md-contracts.md)** — `AI Systems & MCP Servers` · *2026-12-09*
- **[Streaming Unawaited Server Promises Across RSC -> Client Boundaries with `use()`](nextjs/passing-promises-across-rsc-client-boundaries.md)** — `Next.js & App Router` · *2026-11-20*
<!-- RECENT-TILS:END -->

## Categories

- [AI Systems & MCP Servers](#ai-systems-mcp-servers) (3)
- [macOS, Git & Developer Tooling](#macos-git-developer-tooling) (2)
- [Next.js & App Router](#nextjs-app-router) (5)
- [Core Web Vitals & Technical SEO](#core-web-vitals-technical-seo) (5)
- [React 19 & TypeScript](#react-19-typescript) (4)

---

### AI Systems & MCP Servers

- [Stopping AI-Generated "Test Slop" with an `AGENTS.md` Testing Contract](ai-mcp/stopping-ai-test-slop-with-agents-md-contracts.md) — *2026-12-09*
- [Why `console.log()` Corrupts `stdio` MCP Servers](ai-mcp/mcp-server-stdout-jsonrpc-corruption.md) — *2026-11-17*
- [Two-Pass Structured Brief + Prose Generation with Zod Quality Gates](ai-mcp/two-pass-structured-generation-zod-gates.md) — *2026-11-09*

### macOS, Git & Developer Tooling

- [Automatic Per-Remote Git Identity Switching with `includeIf` (`hasconfig`)](macos-dx/url-scoped-git-identities-with-includeif.md) — *2026-11-15*
- [Tracing Zombie Listening TCP Ports on macOS Back to Repo CWDs & `launchd`](macos-dx/finding-zombie-port-listeners-on-macos.md) — *2026-11-02*

### Next.js & App Router

- [Migrating from Deprecated `priority` to `preload` + `fetchPriority` in Next.js 16](nextjs/nextjs-16-image-preload-replaces-priority.md) — *2026-12-09*
- [Streaming Unawaited Server Promises Across RSC -> Client Boundaries with `use()`](nextjs/passing-promises-across-rsc-client-boundaries.md) — *2026-11-20*
- [Isolating Request Cookies from Cached Shells with `'use cache'`](nextjs/cache-components-use-cache-dynamic-boundaries.md) — *2026-11-18*
- [Zero-Compute Static XML & `llms.txt` Route Handlers in App Router](nextjs/route-handler-static-rss-without-edge-pitfalls.md) — *2026-11-14*
- [Catching Accidental `'use client'` Barrel-File Chunk Bloat in CI](nextjs/auditing-client-bundle-bloat-from-barrel-imports.md) — *2026-11-11*

### Core Web Vitals & Technical SEO

- [Slicing RSC Props and Cookie-First Auth for Mobile Lighthouse](performance-seo/slicing-rsc-props-and-cookie-first-auth-for-lighthouse.md) — *2026-12-12*
- [Fixing "Duplicate without user-selected canonical" on `/llms-full.txt`](performance-seo/canonical-link-header-for-llms-full-txt.md) — *2026-12-09*
- [Linking `Person`, `WebSite`, and `BlogPosting` Entities in a Single JSON-LD `@graph`](performance-seo/json-ld-entity-graph-id-linking.md) — *2026-11-19*
- [Why Multiple `priority` Images Hurt Mobile LCP Instead of Helping](performance-seo/preventing-lcp-priority-cannibalization.md) — *2026-11-13*
- [Zero-CLS Webfont Swaps with `next/font` Fallback Metric Overrides](performance-seo/cls-zero-font-swap-metric-overrides.md) — *2026-11-03*

### React 19 & TypeScript

- [Flattening 2D Grids into Typed Arrays (`Uint8Array` / `Uint16Array`) for 60fps UIs](react-typescript/flattening-2d-grids-into-typed-arrays.md) — *2026-12-12*
- [Avoiding React 19 SSR Hydration Mismatches with Persisted Zustand Stores](react-typescript/zustand-ssr-hydration-without-mismatch.md) — *2026-11-16*
- [Preserving Literal Key Inference in Config Maps with TypeScript `satisfies`](react-typescript/satisfies-for-narrow-config-maps.md) — *2026-11-08*
- [Composing User Cancellation and Timeouts with `AbortSignal.any()`](react-typescript/abort-signals-in-debounced-search-effects.md) — *2026-11-05*

---

## Adding a Note

1. Create `<category>/<slug>.md` starting with `# Title` and `> Date: YYYY-MM-DD`.
2. Run `npm run build` to update the count and index in `README.md`.
