# Multi-Locale pSEO & Anti-Cannibalization Audit Report — VectorMaker

**Product:** VectorMaker  
**Locales Audited:** `en` (US), `de`, `fr`, `es`, `it`, `pl`

---

## 1. Locale Matrix & Architecture Summary
- **Active Locales:** 6 (`en`, `de`, `fr`, `es`, `it`, `pl`)
- **Architecture:** Static Next.js App Router export with per-locale SEO config modules (`config/seo/{en,de,fr,es,it,pl}/`) and `public/_redirects` on Cloudflare Pages.
- **Primary Risks Identified:** Keyword cannibalization in `fr` and `es` between generic `image-to-*` and `png-to-*` / `vectorize-*` slugs; incomplete reciprocal `hreflang` on legal, pricing, and converter pages; potential orphan routes in localized directories and header/footer navigation.

---

## 2. 🔴 Cannibalization & 301 Consolidation Plan

| Locale | Redirect From (Retired) | 301 Target (Pillar) | Absorbed Keywords / Intent | Internal Links to Update |
| :--- | :--- | :--- | :--- | :--- |
| `es` | `/es/convert/convertir-png-en-dxf` | `/es/convert/convertir-imagen-en-dxf` | PNG transparency + laser DXF intent | `LanguageSwitcher.tsx`, `EsFormatsDirectorySection.tsx`, `sitemap` |
| `es` | `/es/convert/convertir-imagen-en-svg` | `/es/convert/vectorizar-imagen-gratis` | Universal image-to-SVG (6.6k volume pillar) | `LanguageSwitcher.tsx`, `EsFormatsDirectorySection.tsx`, `sitemap` |
| `fr` | `/fr/convert/convertir-png-en-dxf` | `/fr/convert/convertir-image-en-dxf` | PNG-to-DXF laser cutting queries | `LanguageSwitcher.tsx`, `FrFormatsDirectorySection.tsx`, `Footer.tsx`, `Header.tsx` |
| `fr` | `/fr/convert/vectoriser-une-image-gratuit` | `/fr/convert/convertir-image-en-svg` | Free image vectorization + SVG conversion | `LanguageSwitcher.tsx`, `FrFormatsDirectorySection.tsx`, `Footer.tsx`, `Header.tsx` |
| `de` | *(Keep 14-page cluster intact)* | — | Zero cannibalization detected | Verify canonicals & directory links |

---

## 3. 🔗 `hreflang` & Orphan Page Audit
- **Reciprocal `hreflang` Gaps:** Legal pages (`/pricing`, `/privacy`, `/terms`, `/de/impressum`, `/de/agb`, `/de/datenschutz`, `/fr/cgv`, `/fr/mentions-legales`, `/es/aviso-legal`, `/it/note-legali`) and converter `[slug]` templates required full bidirectional `hreflang` alignment.
- **Orphan Page Risk:** Localized format directories (`DeFormatsDirectorySection.tsx`, `EsFormatsDirectorySection.tsx`, `FrFormatsDirectorySection.tsx`) and `Footer.tsx` / `Header.tsx` needed updates so every active route is reachable in ≤ 3 clicks.

---

## 4. 🌍 Local Intent, Currency & Compliance Checklist
- **Honest Freemium Alignment:** French metadata updated to `'Aperçu Studio Gratuit'`; English high-value pages aligned to `'Free Live Studio Test'` and `'Free Live 3D Hoop Simulator'` to match actual product behavior.
- **Currency & Plan Consistency:** EU locales (`de`, `fr`, `es`, `it`, `pl`) standardized on `EUR` pricing and Paddle plan names (`Maker Pack` & `Studio Pro`), with English UI leaks removed from localized studios.
- **Mobile Navigation:** Standardized `16px` mobile navigation across localized headers.

---

## 5. 72-Hour Execution Plan
1. **Priority 1 (`LAUNCH-BLOCKING`):** Add 4 permanent `301` redirects in `public/_redirects` for `es` and `fr` overlapping slugs; purge retired URLs from `LanguageSwitcher.tsx`, directory components, and `sitemap`.
2. **Priority 2 (`LAUNCH-BLOCKING`):** Enforce reciprocal `hreflang` across all 6 locales (including legal and pricing pages) and connect all routes to `Footer.tsx` and `*FormatsDirectorySection.tsx` for zero orphan pages.
3. **Priority 3 (`FAST-FOLLOW`):** Align localized H2s/badges, EUR pricing, and Paddle plan names (`Maker Pack` & `Studio Pro`) across EU locales.
