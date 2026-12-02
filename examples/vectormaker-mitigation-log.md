# VectorMaker — Multi-Locale pSEO Mitigation Log

Summary of production fixes executed in [vector-maker](https://github.com/andrewzhigun-alt) to eliminate keyword cannibalization, fix reciprocal `hreflang`, and ensure zero orphan pages across 6 locales (`en`, `de`, `fr`, `es`, `it`, `pl`).

---

## 1. 301 Redirects & Intent Consolidation (`fr` & `es`)

Implemented in `public/_redirects` and `config/seo/{fr,es}/{laser,utilities}.ts`:

```text
# French consolidation (commit c4ab1c4)
/fr/convert/convertir-png-en-dxf            /fr/convert/convertir-image-en-dxf     301
/fr/convert/vectoriser-une-image-gratuit    /fr/convert/convertir-image-en-svg     301

# Spanish consolidation (commit 4b65b82)
/es/convert/convertir-png-en-dxf            /es/convert/convertir-imagen-en-dxf    301
/es/convert/convertir-imagen-en-svg         /es/convert/vectorizar-imagen-gratis   301
```

- **Internal Links Purged:** Updated `components/LanguageSwitcher.tsx`, `components/Header.tsx`, `components/Footer.tsx`, `FrFormatsDirectorySection.tsx`, `EsFormatsDirectorySection.tsx`, and `sitemap` to point strictly to canonical pillar URLs.
- **German Cluster (`de`):** Preserved clean 14-page cluster with zero cannibalization.

---

## 2. Reciprocal `hreflang` & Zero Orphan Pages (`commit 4822552`)

- **Bidirectional `hreflang`:** Added/aligned reciprocal `hreflang` across root, pricing, legal, and `[slug]` converter routes in `app/layout.tsx`, `app/pricing/`, `app/privacy/`, `app/terms/`, `app/de/*`, `app/fr/*`, `app/es/*`, and `app/it/*`.
- **Zero Orphan Pages:** Connected all active programmatic routes and guides in `components/Footer.tsx`, `components/Header.tsx`, `DeFormatsDirectorySection.tsx`, `EsFormatsDirectorySection.tsx`, and `FrFormatsDirectorySection.tsx`.

---

## 3. High-Value Query Optimization Without Duplication (`commit 9cbf6a3`)

Instead of creating duplicate pages, existing pillar routes in `config/seo/en/` absorbed high-intent queries:
- `/convert/png-to-svg` → targeted `'convert png to svg for cricut'` & `'png to svg for cricut'` with **Free Live Studio Test**.
- `/convert/svg-to-dst-stitches` → targeted `'convert svg to dst'` & `'svg to dst converter'` with **Free Live 3D Hoop Simulator**.
- `/convert/image-to-cut-file` → targeted `'convert image to cricut cut file'`.

---

## 4. EU Localization & Billing Parity (`bdcee0f`, `f5c3111`, `8be9443`)

- Deployed complete **Italian (`/it`)** localization (16 converter routes + hub + `note-legali`) and **Polish (`/pl`)** localization with unified `EUR` pricing and `16px` mobile navigation.
- Aligned plan names with Paddle (`Maker Pack` & `Studio Pro`) and removed English UI leaks across localized studios.
