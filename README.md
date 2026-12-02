# Multi-Locale Programmatic SEO & Anti-Cannibalization Architect

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Domain: International pSEO](https://img.shields.io/badge/Domain-International%20pSEO%20%26%20i18n-emerald.svg)](#the-5-international-pseo-pillars)
[![Part of: Web Product Growth Skills](https://img.shields.io/badge/Suite-Web%20Product%20Growth%20Skills-purple.svg)](#web-product-growth-skills-suite)

An engineering-grade AI skill (`SKILL.md`) for auditing and scaling **multi-locale Programmatic SEO (pSEO)** across international markets without **keyword cannibalization**, **broken `hreflang` graphs**, or **orphan pages**.

Unlike generic translation checklists that simply run English URLs through an LLM, this skill enforces **search-intent consolidation (301 redirects)**, **100% reciprocal `hreflang` integrity**, **zero-orphan crawl paths**, and **local currency/legal compliance**—backed by a production case study across 6 locales (`US`, `DE`, `FR`, `ES`, `IT`, `PL`).

---

## The 5 International pSEO Pillars

```text
┌────────────────────────────────────────────────────────────────────────┐
│                    5 INTERNATIONAL pSEO PILLARS                        │
├────────────────────────────────────────────────────────────────────────┤
│ 1. Search Intent Consolidation & 301 Anti-Cannibalization              │
│ 2. Reciprocal hreflang Graph Integrity (No 301/404 Targets)            │
│ 3. Zero Orphan Pages & <= 3-Click Crawl Architecture                   │
│ 4. Native Search Slang & Honest Freemium Intent Alignment              │
│ 5. Local Currency (EUR/USD) & Regional Legal Compliance                │
└────────────────────────────────────────────────────────────────────────┘
```

---

## Repository Structure

```text
multilocale-pseo-architect/
├── README.md                                 # Repository guide & suite overview
├── SKILL.md                                  # Core AI agent skill specification
├── LICENSE                                   # MIT License
├── .gitignore
├── templates/
│   ├── 01-locale-matrix-brief.md             # Blank multi-locale audit brief
│   └── 02-pseo-audit-report-template.md      # Clean Markdown audit report template
└── examples/
    ├── vectormaker-locale-brief.md           # Production case study: 6-locale brief
    ├── vectormaker-pseo-audit-report.md      # Production case study: cannibalization & hreflang audit
    └── vectormaker-mitigation-log.md         # Production case study: 301s, hreflang & link fixes
```

---

## How to Install and Use

### 1. In AI-Assisted IDEs (Antigravity, Cursor, Windsurf)
Copy `SKILL.md` into your project's agent skills directory:

```bash
mkdir -p .agents/skills/multilocale-pseo-architect
cp ~/Developer/multilocale-pseo-architect/SKILL.md .agents/skills/multilocale-pseo-architect/SKILL.md
```

### 2. In Claude Projects / Custom GPTs
1. Create a Project or Custom GPT named **Multi-Locale pSEO Architect**.
2. Paste `SKILL.md` into the System Instructions.
3. Attach `templates/01-locale-matrix-brief.md` as reference knowledge.

### 3. Quick-Start Execution Prompt

```markdown
Act as the Multi-Locale Programmatic SEO & Anti-Cannibalization Architect defined in SKILL.md.
Audit the attached locale matrix brief across all 5 International pSEO Pillars.
Identify overlapping search intents to consolidate via 301 redirects, flag broken or missing
reciprocal hreflang tags, list any orphan pages, and output a 72-hour execution plan.
```

---

## Web Product Growth Skills Suite

| Skill | Focus | Status |
| :--- | :--- | :--- |
| [web-product-premortem](https://github.com/andrewzhigun-alt/web-product-premortem) | Pre-launch risk audit across SEO, UX, paywall, performance & billing | Live |
| **multilocale-pseo-architect** | Multi-locale pSEO, 301 anti-cannibalization, `hreflang` & zero-orphan crawl | **Current** |
| [rich-snippets-jsonld-scaler](https://github.com/andrewzhigun-alt/rich-snippets-jsonld-scaler) | Scaling localized `Product` JSON-LD with EUR/USD offers & cluster reviews | Live |
| [local-market-competitor-benchmark](https://github.com/andrewzhigun-alt/local-market-competitor-benchmark) | Country-level competitor & keyword cluster research before locale launch | Live |
| [utility-saas-cro-auditor](https://github.com/andrewzhigun-alt/utility-saas-cro-auditor) | Above-the-fold dropzone UX, pricing alignment & conversion optimization | Live |
