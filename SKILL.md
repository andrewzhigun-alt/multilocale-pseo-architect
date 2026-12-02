---
name: multilocale-pseo-architect
description: >
  Multi-locale Programmatic SEO (pSEO) & Anti-Cannibalization Architect for SaaS and web
  utilities expanding across international markets. Audits keyword cannibalization, 301
  intent consolidation, reciprocal hreflang graphs, orphan pages, and localized currency/legal
  alignment across 5+ locales.
license: MIT
metadata:
  version: 1.0.0
  category: seo-and-growth-engineering
  domain: international-pseo-and-i18n
  updated: 2026-12-02
  tech-stack: programmatic-seo, i18n, hreflang, 301-redirects, nextjs, canonicals
  tags:
    - programmatic-seo
    - multilocale-seo
    - hreflang
    - keyword-cannibalization
    - i18n
    - technical-seo
    - nextjs-seo
---

# Multi-Locale Programmatic SEO & Anti-Cannibalization Architect

## Overview

Expanding a web utility or Micro-SaaS into multiple languages (e.g., EN, DE, FR, ES, IT, PL) fails when teams simply translate English URLs 1:1. The result is **keyword cannibalization** (multiple pages fighting for the same search intent), **broken or asymmetric `hreflang` graphs**, **orphan landing pages** excluded from crawlers, and **currency/legal mismatches** that destroy conversion.

This skill provides a strict architectural audit and consolidation blueprint across **5 International pSEO Pillars**, triaging findings into **Critical Blockers**, **Quick Consolidations**, and **Anti-Patterns to Avoid**.

**Language Rule:** Always generate the audit report in the exact language used by the user in their prompt.

---

## The 5 International pSEO Pillars (Mandatory Audit)

### Pillar 1: Search Intent Consolidation & Anti-Cannibalization
- **Overlap Detection:** Identify pairs of programmatic pages targeting the same underlying user intent within a locale (e.g., `image-to-dxf` vs. `png-to-dxf`, or `image-to-svg` vs. `vectorize-image-free`).
- **301 Consolidation Strategy:** Merge overlapping pages into the highest-volume/highest-intent pillar URL via permanent `301` redirects, absorbing secondary modifiers (e.g., `PNG`, `transparent`, `free`) into H2s/FAQs of the canonical target.
- **Internal Link Purge:** Ensure `LanguageSwitcher`, navigation menus, footers, directory sections, and `sitemap.xml` point *only* to surviving canonical URLs—never to redirected URLs.

### Pillar 2: Reciprocal `hreflang` Graph Integrity
- **100% Bidirectionality:** Every localized page (including `/pricing`, `/terms`, `/privacy`, `/impressum`, and converter pages) must output self-referencing `hreflang` + reciprocal `hreflang` links to all existing equivalents + `x-default`.
- **Asymmetry & Dead Ends:** Flag any `hreflang` pointing to a 301-redirected slug, a 404, or a non-canonical URL. When a page is consolidated via 301 in one locale, update `hreflang` mappings across *all* other locales immediately.

### Pillar 3: Zero Orphan Pages & Crawl Architecture
- **Internal Link Reachability:** Every programmatic route in `sitemap.xml` must be reachable within ≤ 3 clicks from the locale homepage via hub pages, format directories, or footer links.
- **Locale-Specific Navigation:** Verify that localized homepages and directories link to that locale's active converter slugs (not untranslated English fallbacks).

### Pillar 4: Honest Intent & Local Market Alignment
- **Native Craft / Domain Slang:** Reject literal machine-translated slugs. Use native search terms validated against local search demand (e.g., German *Vektordatei* / *Plottdatei*, Spanish *vectorizar imagen gratis*).
- **Honest Freemium Framing:** Align meta titles/descriptions with actual product access (e.g., *Free Live Studio Preview* rather than misleading "100% free unlimited download" if export is paid) to prevent pogo-sticking and bounce-rate penalties.

### Pillar 5: Local Currency, Billing & Legal Compliance
- **Currency & Pricing Parity:** Ensure EU/regional locales display localized currency (e.g., `EUR`) and unified plan names matching the Merchant of Record (Paddle/Stripe).
- **Mandatory Legal Routes:** Verify required regional legal pages exist and are cross-linked (`Impressum` + `Datenschutz` + `AGB` for DE; `Mentions légales` + `CGV` for FR; `Aviso legal` for ES; `Note legali` for IT).

---

## Classification & Triage Rules

1. **🔴 LAUNCH-BLOCKING (Fix Before Indexing / Traffic):**
   - Broken/non-reciprocal `hreflang` loops, `hreflang` pointing to 301/404s, active keyword cannibalization splitting authority between 2+ URLs, or missing mandatory regional legal pages.
2. **🟡 CONSOLIDATE / FAST-FOLLOW (Fix Within 14 Days):**
   - Orphan programmatic pages missing from hub/directory links, internal links pointing to redirected URLs, or literal-translated slugs underperforming native idioms.
3. **🟢 DO NOT BUILD (Anti-Patterns / Waste of Effort):**
   - Creating separate landing pages for every minor file-extension permutation (`jpg-to-svg`, `jpeg-to-svg`, `png-to-svg-transparent`) when search intent is identical. Consolidate into one strong pillar page instead.

---

## Output Report Structure

1. **Locale Matrix & Architecture Summary:** Active locales, route count per locale, and current `hreflang` / redirect setup.
2. **🔴 Cannibalization & 301 Consolidation Plan (Markdown Table):**
   `| Locale | Redirect From (Retired) | 301 Target (Pillar) | Absorbed Keywords | Internal Links to Update |`
3. **🔗 `hreflang` & Orphan Page Audit:** Missing reciprocal tags, broken cross-locale mappings, and orphan routes needing directory links.
4. **🌍 Local Intent, Currency & Compliance Checklist:** Slang/title alignment, currency consistency, and mandatory legal routes per country.
5. **72-Hour Execution Plan:** Exact code, config (`_redirects`, `sitemap`, `LanguageSwitcher`), and internal-link updates in priority order.
