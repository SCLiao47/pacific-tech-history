# Pacific Tech History Explorer

An interactive, single-file web encyclopedia of major technology companies across the Pacific region — USA, Japan, and Taiwan — spanning from the 1880s to today.

Built as a personal research and learning tool. No framework, no build step, no server. Open `index.html` in any browser and it works.

---

## What it does

The explorer has four views that share a single in-memory dataset:

| View | Description |
|---|---|
| **Timeline** | Chronological list of companies, grouped by era. Click any card to expand its full origin story, pivotal moments, near-failure history, and cultural impact. |
| **Grid** | Card mosaic for quick visual scanning. Clicking a card navigates to its Timeline entry. |
| **Sector compare** | Table showing which companies exist per sector × region, with counts. |
| **Sector swim lanes** | The main research view. A horizontal event timeline where each company is a swim lane, events are colored dots, and macro historical forces appear as semi-transparent band overlays. Multiple sectors can be stacked on a shared time axis. |

Filters (sector, region) and a text search apply to Timeline, Grid, and Sector compare. The swim-lane view has its own sector multi-picker.

---

## Data architecture

Everything lives in `index.html`. There is no external database, API, or build process. The data layer is three plain JavaScript arrays/objects:

### `companies[]`
The core encyclopedia. One object per company with these fields:

```js
{
  id: number,
  name: string,
  year: number,           // founding year
  region: "USA" | "Japan" | "Taiwan",
  sector: "Software" | "Internet" | "Telecom" | "EV-Robotics" | "Semiconductors",
  tagline: string,        // one-line description shown on collapsed cards
  origin: string,         // founding story paragraph
  pivots: string[],       // array of "YEAR: description" strings
  nearfail: string,       // near-failure moment paragraph
  impact: string          // cultural/industry impact paragraph
}
```

### `sectorEvents{}`
Powers the swim-lane view. Keyed by sector name, each value is an array of typed event objects:

```js
{
  company: string,        // must match a name in companies[]
  year: number,
  type: "founded" | "product" | "pivot" | "crisis",
  title: string,
  detail: string          // shown in hover tooltip
}
```

### `sectorBands{}`
Macro historical forces shown as background band overlays in the swim-lane view. Keyed by sector name:

```js
{
  ys: number,             // band start year
  ye: number,             // band end year
  label: string,          // short label shown in the band tab
  color: string,          // hex color
  detail: string          // shown in hover tooltip
}
```

---

## Current coverage

**31 companies** across 5 sectors and 3 regions:

| Sector | USA | Japan | Taiwan |
|---|---|---|---|
| Software & OS | IBM, Microsoft, Apple, Oracle | Fujitsu, Toshiba | ASUS, Acer |
| Internet & social | Amazon, Google, Netflix, Meta, YouTube, Twitter/X, Zoom | Sony, Rakuten, LINE, Yahoo Japan, Nintendo | — |
| Telecom | — | NEC, NTT, SoftBank, Hitachi, Panasonic, Sharp, Kyocera | — |
| EV & Robotics | Tesla, SpaceX | Honda | — |
| Semiconductors | — | — | TSMC, Foxconn, MediaTek |

**AI companies backlog** — tracked separately, not yet in main dataset:
OpenAI, Anthropic, DeepMind, Stability AI, Midjourney, xAI, Perplexity, Cohere, Mistral

---

## File structure

```
pacific-tech-history/
├── index.html          # The entire application — data + UI + logic
├── README.md           # This file
├── ROADMAP.md          # Planned features, prioritised
├── BACKLOG.md          # Detailed backlog items and research notes
├── docs/
│   └── data-schema.md  # Reference for the data structures (see above)
└── skills/
    └── README.md       # Planned Claude Code skills for data entry
```

---

## How to run

```bash
# Option 1: just open the file
open index.html

# Option 2: serve locally (avoids any browser file:// restrictions)
python3 -m http.server 8080
# then visit http://localhost:8080
```

---

## How to add a company

1. Add an entry to the `companies[]` array in `index.html` following the schema above. Give it a unique `id`.
2. Add corresponding events to `sectorEvents[sector]` for the swim-lane view.
3. Update `logos{}` with a short abbreviation for the logo mark (2–4 characters).
4. If the company belongs to a new sector, add a `sectorBands` entry and update the filter buttons in the HTML.

For systematic data entry, see `skills/README.md` — two Claude Code skills are planned to automate research and formatting.

---

## Design decisions

- **Single HTML file** — no build tooling, no dependencies, no deployment friction. The whole project is one file you can email, share, or open offline.
- **SVG for swim lanes** — the swim-lane view generates SVG programmatically rather than using a charting library. This gives precise pixel control for the frozen label column / scrollable body split and the layered band/dot rendering order.
- **Global time axis** — all sectors use `GLOBAL_MIN=1885` and `PX_PER_YEAR=14` constants, ensuring every sector's swim lane uses the same horizontal scale regardless of which sectors are visible.
- **Additive data structure** — the `companies[]` array and `sectorEvents{}` object are independent. Adding swim-lane data for a company doesn't require modifying its company record, and vice versa.
