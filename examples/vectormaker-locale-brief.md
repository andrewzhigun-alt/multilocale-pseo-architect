# Multi-Locale pSEO Audit — VectorMaker Input Brief

## 1. Product & Tech Stack
- **Product Name / Domain:** VectorMaker (`vector-maker`)
- **Framework & Hosting:** Next.js App Router (Static Export) + Cloudflare Pages
- **Redirect Mechanism:** `public/_redirects`
- **Monetization / MoR:** Freemium live preview & machine test + Paddle (`Maker Pack` & `Studio Pro`)

## 2. Active Locales Matrix (6 Locales)
| Locale Code | URL Prefix | Currency | Mandatory Legal Routes | Status |
| :--- | :--- | :--- | :--- | :--- |
| `en` | `/` | `USD` | `/terms`, `/privacy` | Live |
| `de` | `/de` | `EUR` | `/de/impressum`, `/de/datenschutz`, `/de/agb` | Live (14-page cluster) |
| `fr` | `/fr` | `EUR` | `/fr/mentions-legales`, `/fr/politique-de-confidentialite`, `/fr/cgv` | Live |
| `es` | `/es` | `EUR` | `/es/aviso-legal`, `/es/politica-de-privacidad`, `/es/condiciones-generales` | Live (19 converter routes) |
| `it` | `/it` | `EUR` | `/it/note-legali` + privacy/terms | Live (16 converter routes + hub) |
| `pl` | `/pl` | `EUR` | Localized legal compliance | Live |

## 3. Programmatic Route Clusters
- **Laser / DXF:** `image-to-dxf`, `png-to-dxf` (and localized equivalents in FR/ES)
- **Utilities / SVG:** `image-to-svg`, `vectorize-image` (and localized equivalents in FR/ES)
- **Plotter / Cut Files:** `png-to-svg` (Cricut), `image-to-cut-file`, Brother ScanNCut FR landing page
- **Embroidery / DST:** `svg-to-dst-stitches`, `image-to-embroidery-dst`, `logo-to-embroidery-dst`

## 4. Suspected Pain Points Before Consolidation
- In **ES** and **FR**, separate pages for `png-to-dxf` vs. `image-to-dxf` and `image-to-svg` vs. `vectorize-image-free` were splitting search intent.
- Several legal, pricing, and converter routes had incomplete **reciprocal `hreflang`** links.
- Newly added guides or localized converter pages risked becoming **orphan pages** without directory/footer links.
- Some localized headings/badges and pricing labels (`Maker Pack` / `Studio Pro`) needed alignment with Paddle and honest freemium framing.
