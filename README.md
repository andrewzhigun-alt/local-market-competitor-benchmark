# Local Market Competitor & Keyword Cluster Benchmark

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Domain: International GTM & SEO](https://img.shields.io/badge/Domain-International%20GTM%20%26%20Research-emerald.svg)](#the-5-country-benchmark-pillars)
[![Part of: Web Product Growth Skills](https://img.shields.io/badge/Suite-Web%20Product%20Growth%20Skills-purple.svg)](#web-product-growth-skills-suite)

An engineering- and growth-focused AI skill (`SKILL.md`) for running **country-level competitor benchmarks, buyer psychology audits, and native keyword clustering** before launching a SaaS or web utility into a new international market.

Built from a real **DACH (`DE`/`AT`/`CH`) & EU (`IT`/`PL`) market expansion case study**—analyzing top-5 SERP competitors per cluster, subscription aversion (*"Kein Abo"*), DSGVO/WASM trust triggers, and local payment adaptation.

---

## The 5 Country Benchmark Pillars

```text
┌────────────────────────────────────────────────────────────────────────┐
│                    5 COUNTRY BENCHMARK PILLARS                         │
├────────────────────────────────────────────────────────────────────────┤
│ 1. Cluster-by-Cluster Top-5 SERP Competitor Matrix                     │
│ 2. Local Buyer Psychology & Regulatory Triggers (DSGVO / No-Sub)       │
│ 3. Native Domain Slang & Programmatic Keyword Clustering               │
│ 4. Regional Payment & Checkout Localization (PayPal, Klarna, BLIK)     │
│ 5. Localized Social Proof & Educational Guide ("Ratgeber") Roadmap     │
└────────────────────────────────────────────────────────────────────────┘
```

---

## Repository Structure

```text
local-market-competitor-benchmark/
├── README.md                                        # Repository guide & suite overview
├── SKILL.md                                         # Core AI agent skill specification
├── LICENSE                                          # MIT License
├── .gitignore
├── templates/
│   ├── 01-market-benchmark-brief.md                 # Blank country research brief
│   └── 02-competitor-benchmark-report-template.md   # Clean Markdown benchmark template
└── examples/
    ├── vectormaker-dach-brief.md                    # Production case study: DACH/EU brief
    ├── vectormaker-dach-benchmark-report.md         # Production case study: Top-5 per cluster
    └── vectormaker-localization-action-log.md       # Production case study: GTM & keyword rollout
```

---

## How to Install and Use

### 1. In AI-Assisted IDEs (Antigravity, Cursor, Windsurf)
Copy `SKILL.md` into your project's agent skills directory:

```bash
mkdir -p .agents/skills/local-market-competitor-benchmark
cp ~/Developer/local-market-competitor-benchmark/SKILL.md .agents/skills/local-market-competitor-benchmark/SKILL.md
```

### 2. In Claude Projects / Custom GPTs
1. Create a Project or Custom GPT named **Local Market Competitor Benchmark**.
2. Paste `SKILL.md` into the System Instructions.
3. Attach `templates/01-market-benchmark-brief.md` as reference knowledge.

### 3. Quick-Start Execution Prompt

```markdown
Act as the Local Market Competitor & Keyword Cluster Benchmark strategist defined in SKILL.md.
Analyze the attached target country brief across all 5 Country Benchmark Pillars.
Produce a Top-5 SERP competitor matrix per product cluster, surface local pricing and privacy
triggers, map native domain slang, and output a prioritized GTM action plan.
```

---

## Web Product Growth Skills Suite

| Skill | Focus | Status |
| :--- | :--- | :--- |
| [web-product-premortem](https://github.com/andrewzhigun-alt/web-product-premortem) | Pre-launch risk audit across SEO, UX, paywall, performance & billing | Live |
| [multilocale-pseo-architect](https://github.com/andrewzhigun-alt/multilocale-pseo-architect) | Multi-locale pSEO, 301 anti-cannibalization, `hreflang` & zero-orphan crawl | Live |
| [rich-snippets-jsonld-scaler](https://github.com/andrewzhigun-alt/rich-snippets-jsonld-scaler) | Scaling localized `Product` JSON-LD with EUR/USD offers & cluster reviews | Live |
| **local-market-competitor-benchmark** | Country-level competitor & keyword cluster research before locale launch | **Current** |
| [utility-saas-cro-auditor](https://github.com/andrewzhigun-alt/utility-saas-cro-auditor) | Above-the-fold dropzone UX, pricing alignment & conversion optimization | Live |
