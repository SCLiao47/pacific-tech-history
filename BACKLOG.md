# Backlog

This file tracks specific tasks, research notes, known bugs, and decision history. It is meant to be updated frequently and used as working memory for Claude Code sessions.

---

## Active bugs

| ID | Description | Status |
|---|---|---|
| BUG-01 | Swim-lane band tabs overlap when two bands cover adjacent years in the same sector | Open |
| BUG-02 | Year labels above event dots can overlap when two events are in the same year | Open |
| BUG-03 | On very narrow viewports (<600px), the frozen label column clips into the scroll area | Open |

---

## Data tasks

### Companies needing swim-lane events
These companies exist in `companies[]` but have no corresponding entries in `sectorEvents`. They appear in Timeline/Grid/Compare but are invisible in the swim-lane view.

- Yahoo Japan
- Kyocera
- LINE (has founding event, needs product/pivot events)
- Zoom (has founding event, needs more)

### Companies to add — Taiwan
- **UMC** (United Microelectronics Corp, 1980) — Taiwan's second semiconductor foundry; TSMC's older sibling and early competitor
- **HTC** (1997) — pioneered Android smartphones before Apple; dramatic rise and fall story
- **Wistron** (2001) — major contract manufacturer alongside Foxconn
- **Pegatron** (2008) — Asus spinoff, Apple's second major manufacturer

### Companies to add — South Korea *(new region)*
- **Samsung** (1938/1969 electronics) — the defining Korean tech story; semiconductors, displays, and smartphones
- **LG Electronics** (1958) — displays, home appliances, briefly mobile
- **SK Hynix** (1983) — world's second-largest memory chip maker; critical DRAM/NAND player
- **Kakao** (2010) — Korea's LINE equivalent; messaging → super-app
- **Naver** (1999) — Korea's dominant search and internet portal; also LINE's parent

### Companies to add — China *(new region)*
- **Huawei** (1987) — telecom equipment giant; US export ban story is one of the most important in recent tech
- **Alibaba** (1999) — China's Amazon + AWS; Jack Ma origin story
- **Tencent** (1998) — WeChat, gaming, super-app; different model from Western social media
- **Baidu** (2000) — China's Google
- **ByteDance / TikTok** (2012) — the most consequential social media company of the 2020s
- **SMIC** (2000) — China's TSMC attempt; semiconductor self-sufficiency story

### Sector events needing enrichment
- **Software sector**: needs events for the open-source movement (Linux 1991, Apache 1995, GitHub 2008) as cross-company context
- **Telecom sector**: needs NTT DoCoMo as a separate swim lane (it's distinct from NTT group)
- **EV-Robotics sector**: needs BYD (China) and Waymo for a complete picture; also missing the Toyota Prius hybrid era (1997–2010)
- **Semiconductors sector**: needs Intel as a swim lane — its decline from 2016 onward is essential context for TSMC's rise

---

## AI sector backlog

### Companies
| Company | Founded | Key events to capture |
|---|---|---|
| Google DeepMind | 2010 (DeepMind) / 2023 (merged) | AlphaGo (2016), AlphaFold (2020), Gemini (2023) |
| OpenAI | 2015 | GPT-2 (2019), GPT-3 (2020), ChatGPT (2022), GPT-4 (2023), Sora (2024) |
| Anthropic | 2021 | Claude 1 (2023), Claude 2, Claude 3, Constitutional AI paper |
| Meta AI | 2013 (FAIR) | LLaMA (2023), open-source model strategy |
| Microsoft AI | — | Azure OpenAI, Copilot integration (2023), $10B OpenAI investment |
| xAI | 2023 | Grok, X integration |
| Mistral | 2023 | Mistral 7B, Mixtral, EU open-source positioning |
| Cohere | 2019 | Enterprise LLM focus; Command R |
| Perplexity | 2022 | AI search as ChatGPT alternative |
| Stability AI | 2020 | Stable Diffusion (2022); leadership crisis |

### Macro bands for AI sector
| Band | Years | Color | Notes |
|---|---|---|---|
| Transformer era | 2017–2019 | purple | "Attention is All You Need" paper; BERT, GPT-1 |
| Scaling law moment | 2020–2021 | purple | GPT-3 demonstrates emergent capability from scale |
| ChatGPT inflection | 2022–2023 | deep purple | Fastest consumer adoption in history; every major tech company pivots |
| Regulation wave | 2023–present | red | EU AI Act, US executive order, UK AI Safety Summit |
| Open-source vs closed | 2023–present | amber | LLaMA, Mistral challenge the closed API model |
| Agentic AI era | 2024–present | blue | Models become autonomous agents; Claude Code, Devin, etc. |

---

## Skills backlog

Two Claude Code skills to build for systematic data entry. See `skills/README.md` for full spec.

### Skill 1: Company investigation
**Purpose**: Given a company name, research its history and output structured data ready to paste into `index.html`.

**Output format**:
```js
// companies[] entry
{ id: N, name: "...", year: NNNN, region: "...", sector: "...",
  tagline: "...", origin: "...", pivots: [...], nearfail: "...", impact: "..." }

// sectorEvents entry
[ { company: "...", year: NNNN, type: "...", title: "...", detail: "..." }, ... ]

// logos entry
"CompanyName": "ABBR"
```

**Research checklist**:
- [ ] Wikipedia + primary sources for founding date, founders, and original product
- [ ] 3–5 pivotal moments with specific years
- [ ] One near-failure moment (must have a specific year and resolution)
- [ ] 8–12 swim-lane events covering the company's full history
- [ ] Verify all years against at least two sources

### Skill 2: Ecosystem landscape
**Purpose**: Given a sector name and optional region filter, research the competitive landscape and output both event data and macro band data.

**Output format**:
```js
// sectorEvents[sector] entries (for each company)
{ company: "...", year: NNNN, type: "...", title: "...", detail: "..." }

// sectorBands[sector] entries
{ ys: NNNN, ye: NNNN, label: "...", color: "...", detail: "..." }
```

**Research checklist**:
- [ ] Identify 5–10 companies that define the sector's history in that region
- [ ] Identify 3–5 macro forces that affected the whole sector simultaneously
- [ ] Each band should have a clear start year, peak/end year, and 2-sentence description
- [ ] Cross-check band dates against individual company events for consistency

---

## Decision log

A record of significant design choices made during development, and why.

| Date | Decision | Rationale |
|---|---|---|
| Apr 2026 | Single HTML file architecture | No build tooling, no deployment friction. Shareable as a single file. |
| Apr 2026 | SVG-based swim lanes rather than a charting library | Needed precise control over frozen label column + scrollable body split; charting libraries don't support this layout pattern cleanly |
| Apr 2026 | Global fixed time axis (`GLOBAL_MIN=1885`, `PX_PER_YEAR=14`) | Per-sector dynamic scaling made sectors incomparable when stacked; fixed constants ensure every sector uses the same coordinate space |
| Apr 2026 | Additive data structure (`companies[]` separate from `sectorEvents{}`) | Allows partial data entry — a company can have a full card profile before it has swim-lane events, and vice versa |
| Apr 2026 | AI companies kept in separate backlog | Mixing AI startups (founded 2015–2023) with 100-year-old conglomerates in the same timeline creates confusing scale; AI deserves its own dedicated sector deep-dive |
| Apr 2026 | Letter-mark logos rather than external image URLs | External URLs break offline, get rate-limited, or change; letter marks degrade gracefully and stay consistent with the design system |

---

## Notes on working with Claude Code

When starting a Claude Code session on this project:

1. Point Claude Code at `index.html` as the primary file
2. Reference `ROADMAP.md` for what to work on next
3. Reference this file (`BACKLOG.md`) for specific task details and data formats
4. The three data structures (`companies[]`, `sectorEvents{}`, `sectorBands{}`) are the core — most features are either data additions or UI changes that read from these
5. When adding new companies, always add entries to both `companies[]` and `sectorEvents` — a company that only exists in one structure will behave inconsistently across views
