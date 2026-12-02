# Multi-Locale pSEO Audit — Project Input Brief

Fill out this brief before running the `SKILL.md` prompt.

## 1. Product & Tech Stack
- **Product Name / Domain:** `[e.g., VectorMaker / example.com]`
- **Framework & Hosting:** `[e.g., Next.js App Router (Static Export) + Cloudflare Pages]`
- **Redirect Mechanism:** `[e.g., public/_redirects, next.config.ts, Cloudflare Bulk Redirects]`
- **Monetization / MoR:** `[e.g., Freemium preview + Paddle one-time / subscription]`

## 2. Active Locales Matrix
| Locale Code | URL Prefix | Currency | Legal Pages Present? | Status |
| :--- | :--- | :--- | :--- | :--- |
| `en` | `/` | `USD` | `Terms`, `Privacy` | Live |
| `de` | `/de` | `EUR` | `Impressum`, `Datenschutz`, `AGB` | Live / Planned |
| `fr` | `/fr` | `EUR` | `Mentions légales`, `CGV` | Live / Planned |
| `es` | `/es` | `EUR` | `Aviso legal`, `Condiciones` | Live / Planned |

## 3. Programmatic Route Inventory (Per Locale)
List all programmatic URLs or clusters (e.g., Laser, Plotter, Embroidery, Utilities). Flag any pairs that target similar formats or intents:
- **Cluster A (e.g., Laser / DXF):** `[list slugs per locale]`
- **Cluster B (e.g., Utilities / SVG):** `[list slugs per locale]`
- **Cluster C (e.g., Plotter / Cut Files):** `[list slugs per locale]`

## 4. Known Pain Points & Suspected Cannibalization
- `[e.g., In ES/FR, both png-to-dxf and image-to-dxf exist and split impressions]`
- `[e.g., Legal pages or guide hubs missing reciprocal hreflang]`
- `[e.g., New converter pages not linked from localized directory or footer]`

## 5. Conversion & Messaging Constraints
- **Free Tier Reality:** `[e.g., Free live studio preview/test; paid export]`
- **Pricing Alignment:** `[e.g., Plan names and EUR/USD pricing must match Paddle checkout]`
