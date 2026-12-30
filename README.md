<!-- TODO: add docs/banner.png (referenced below). -->
<div align="center">

<img src="./docs/banner.png" width="100%" alt="Aditeraction" />

# Aditeraction

**The studio website — brand, web and app engineering under one roof.**

[Live site](https://aditeraction.com) · [Features](#-features) · [Tech Stack](#-tech-stack) · [Getting Started](#-getting-started)

[![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38BDF8?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://workers.cloudflare.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](#-license)

</div>

## About

Aditeraction is a founder-led design-and-engineering studio; this is its marketing site. It is a server-rendered React application built on TanStack Start and deployed to Cloudflare Workers, with a file-based Markdown blog, generated SEO/structured-data metadata, and a working enquiry form. Site content (services, plans, FAQs, founder facts) lives in a single typed source of truth so pages and structured data never drift apart.

## ✨ Features

- **Server-rendered on Cloudflare Workers:** TanStack Start renders every route server-side and runs on the Workers runtime, fronted by a custom server entry (`src/server.ts`) that adds security headers and www→apex plus legacy-URL 301 redirects.
- **Markdown blog:** Posts are Markdown files in `content/blog/`; a Vite plugin (`scripts/blog-plugin.ts`) compiles front-matter and body at build time into eager metadata and lazily-loaded HTML chunks, so `marked` and `gray-matter` never ship to the client.
- **SEO & social metadata:** A central `seo()` helper (`src/lib/seo.ts`) emits canonical links, Open Graph/Twitter tags and per-page JSON-LD; the site also serves `sitemap.xml`, `/blog/rss.xml`, `llms.txt` and `llms-full.txt` routes.
- **Optimised SVG brand assets:** SVGO (`svgo.brand.config.mjs`) optimises copies of the read-only masters in `brand/` into `src/assets/brand/`, preserving `viewBox`, fills and accessibility attributes.
- **Typed content source of truth:** `src/lib/site.ts` holds all site copy, services, plans and FAQs as typed data that the components, sitemap and schema all read from.
- **Enquiry form with email delivery:** A TanStack Start server function (`src/lib/contact-server.ts`) validates submissions (with honeypot and time-trap spam guards) and sends mail through Resend, working both with and without client JS.
- **WebGL hero:** An animated particle hero (`src/components/landing/`) runs in a module web worker, with a main-thread fallback.

## 🧱 Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | TanStack Start, TanStack Router |
| UI | React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS v4 |
| Build tool | Vite |
| Content | Markdown (`marked`, `gray-matter`) compiled via a custom Vite plugin |
| Hosting / runtime | Cloudflare Workers (Wrangler) |
| Email | Resend (contact form) |
| Assets | SVGO-optimised SVG brand marks |
| Scroll | Lenis smooth scroll |
| Fonts | Space Grotesk, Inter, JetBrains Mono (`@fontsource-variable`) |
| Package manager / runtime | Bun |

## ✍️ Writing a blog post

Posts live in `content/blog/`, one Markdown file per post — the file name is the URL slug (`my-post.md` → `/blog/my-post`). Copy `content/blog/example-post.md` as a starting point; it documents every supported element.

Front-matter fields (as read by `scripts/blog-plugin.ts` and `src/lib/blog.ts`):

| Field | Required | Notes |
| --- | --- | --- |
| `title` | Yes | Headline and page title. |
| `description` | Yes | Meta description and list summary (aim for ≤155 chars). |
| `date` | Yes | Publish date, `YYYY-MM-DD`; sets list order. |
| `updated` | No | Date of the last meaningful edit, `YYYY-MM-DD`. |
| `tags` | No | Array of short labels, e.g. `[Branding, D2C]`. |
| `image` | No | Social card, site-root-relative path or absolute URL (1200×630). |
| `imageAlt` | No | Alt text for that image. |
| `draft` | No | `true` shows the post in `bun dev` only and strips it from production builds. |

```yaml
---
title: My post title
description: One-line summary for search results and the blog list.
date: 2026-12-30
tags: [Web, Branding]
---
```

Reading time is computed automatically. Images go in `public/media/blog/<slug>/`. Add the file, then deploy — the blog list, sitemap, RSS feed and `llms.txt` update on their own.

## 📁 Project Structure

```
.
├── brand/                     # Read-only master SVG brand marks + favicon
├── content/
│   └── blog/                  # Markdown blog posts (one file per post)
├── public/                    # Static assets (media, OG cards, etc.)
├── scripts/
│   ├── blog-plugin.ts         # Vite plugin: compiles content/blog/*.md
│   ├── compress-proxy.ts      # Brotli proxy for prod-shaped local measurement
│   └── ...                    # Build-time generators (OG cards, world dots, schema check)
├── src/
│   ├── assets/brand/          # SVGO-optimised brand marks (generated)
│   ├── components/            # Layout, home sections, landing hero, UI, motion
│   ├── lib/                   # site.ts, seo.ts, schema.ts, blog.ts, contact-server.ts
│   ├── routes/                # File-based routes (blog, services, work, contact, feeds)
│   ├── server.ts              # Custom Worker entry (headers + redirects)
│   ├── router.tsx             # Router + client entry
│   └── styles/app.css         # Tailwind entry
├── svgo.brand.config.mjs      # Brand SVG optimisation config
├── vite.config.ts             # Vite + Cloudflare + TanStack Start + blog plugin
├── wrangler.jsonc             # Cloudflare Workers config
└── package.json
```

## 🚀 Getting Started

### Prerequisites

- [Bun](https://bun.sh)
- A [Cloudflare](https://dash.cloudflare.com) account for deployment (via Wrangler)

### Install

```bash
bun install
```

### Scripts

| Script | What it does |
| --- | --- |
| `bun dev` | Start the dev server on port 3000 (drafts visible). |
| `bun run build` | Production build (`vite build`). |
| `bun run preview` | Preview the production build locally. |
| `bun run preview:prod` | Build-preview behind a Brotli proxy for prod-shaped Lighthouse measurement. |
| `bun run optimize:brand` | Optimise `brand/*.svg` into `src/assets/brand/` with SVGO. |
| `bun run deploy` | Build and deploy to Cloudflare Workers (`vite build && wrangler deploy`). |
| `bun run cf-typegen` | Generate Cloudflare Worker types (`wrangler types`). |

### Environment variables

| Name | Where | Purpose |
| --- | --- | --- |
| `RESEND_API_KEY` | `.dev.vars` (local) · `wrangler secret put RESEND_API_KEY` (prod) | Resend API key for contact-form email delivery. Without it, enquiries are not sent. |

<!-- TODO: confirm there are no other required env vars / Cloudflare bindings before publishing. -->

## 📄 License

MIT © 2026 Aditya Nandan. See [LICENSE](./LICENSE).

---

<div align="center">

Built by **Aditya Nandan** · [GitHub](https://github.com/adityanandancse) · [Portfolio](https://aditya.aditeraction.com) · [LinkedIn](https://www.linkedin.com/in/theadityanandan/)

</div>
