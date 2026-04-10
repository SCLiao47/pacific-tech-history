# Roadmap

Features are grouped by milestone. Within each milestone, items are roughly priority-ordered. The project follows a "single HTML file first" constraint — features should not require a build step or server unless there is a compelling reason.

---

## Milestone 1 — Data completeness `[in progress]`

The current dataset has good coverage but uneven depth. The swim-lane view in particular needs richer event data to be useful for cross-sector comparison.

- [ ] Enrich `sectorEvents` for all 31 companies in `companies[]` — many have only 3–5 events; target 8–12 per company
- [ ] Add missing Taiwan region companies: UMC, HTC, ASUS network/server division
- [ ] Add South Korea as a region (Samsung, LG, SK Hynix, Kakao, Naver) — major gap in the Pacific story
- [ ] Add China as a region (Huawei, Alibaba, Tencent, ByteDance, Baidu) — essential for semiconductor and internet sector context
- [ ] Backfill `sectorBands` macro events for all 5 existing sectors with more granular bands

---

## Milestone 2 — AI sector deep-dive `[planned]`

The AI backlog has been tracked separately since the project started. This milestone builds the dedicated AI sector view using the swim-lane infrastructure already in place.

- [ ] Create `sectorEvents['AI']` dataset for: OpenAI, Anthropic, Google DeepMind, Meta AI, Microsoft AI, xAI, Mistral, Cohere, Stability AI, Perplexity
- [ ] Create `sectorBands['AI']` for macro forces: transformer era, GPT-3 moment, ChatGPT inflection, regulation wave, open-source vs closed debate
- [ ] Add these companies to `companies[]` with full profiles
- [ ] Add "AI" as a filter sector in the toolbar
- [ ] Consider a cross-sector view showing AI events overlaid on Software/Internet lanes to show how AI disrupted incumbents

---

## Milestone 3 — Swim-lane UX improvements `[planned]`

The swim-lane view works but has usability gaps that become more apparent as data density increases.

- [ ] **Zoom control** — slider to adjust `PX_PER_YEAR` (8–24px) without reloading; useful for seeing dense event clusters vs. the full 140-year span
- [ ] **Click-to-detail panel** — clicking an event dot opens a slide-in panel with full detail rather than relying on hover tooltip (better for touch and keyboard users)
- [ ] **Event filtering by type** — toggle founded/product/pivot/crisis dots on/off, so you can e.g. show only "crisis" events across all sectors to see when industries faced stress simultaneously
- [ ] **Highlight a company** — clicking a company name in the frozen label column dims all other lanes and highlights only that company's events across all visible sectors
- [ ] **"Today" marker** — vertical line at current year with a label, as a visual anchor

---

## Milestone 4 — Skills-based data entry `[planned]`

The current data entry process is manual and time-consuming. Two Claude Code skills will systematise it.

See `skills/README.md` for full specification.

- [ ] **Company investigation skill** — given a company name, researches and outputs a formatted `companies[]` entry + `sectorEvents` array ready to paste into `index.html`
- [ ] **Ecosystem landscape skill** — given a sector name and region, researches and outputs a full `sectorEvents[sector]` dataset + `sectorBands[sector]` array for that sector/region combination

---

## Milestone 5 — Presentation and sharing `[future]`

- [ ] **Permalink / URL state** — encode current view + filters + expanded cards in the URL hash so a specific view can be shared as a link
- [ ] **Export to image** — screenshot the swim-lane canvas to PNG (using `html2canvas` or native browser API)
- [ ] **Embed mode** — a `?embed=1` URL parameter that strips the toolbar/filters for embedding in a blog or presentation
- [ ] **Print stylesheet** — a clean print layout for the Timeline view

---

## Out of scope (decided against)

- **External database / backend** — the single-file constraint is a feature, not a limitation. It keeps the project portable and simple.
- **Real-time data** — this is a curated historical record, not a live feed.
- **User-editable data in the browser** — out of scope for now; the skills-based workflow in Milestone 4 is the preferred data entry path.
