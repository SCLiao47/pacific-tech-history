# Data schema reference

All data in the Pacific Tech History Explorer lives in three JavaScript structures inside `index.html`. This document is the authoritative reference for their schemas.

---

## `companies[]`

The core encyclopedia. Powers the Timeline, Grid, and Sector compare views.

```js
{
  id: number,           // unique integer, increment from last entry
  name: string,         // official company name as commonly known (e.g. "Meta (Facebook)")
  year: number,         // founding year — use the year the legal entity was formed
  region: string,       // one of: "USA" | "Japan" | "Taiwan"
                        // (South Korea and China planned — see ROADMAP)
  sector: string,       // one of: "Software" | "Internet" | "Telecom" | "EV-Robotics" | "Semiconductors"
                        // (AI planned — see ROADMAP)
  tagline: string,      // one punchy sentence shown on collapsed cards, max ~80 chars
                        // format: "[hook] — [what they became]"
                        // example: "A bombed-out repair shop — to a global entertainment giant"
  origin: string,       // 2–4 sentence founding story paragraph
                        // must include: who founded it, where, when, and what the original product was
                        // should include one surprising or humanising detail
  pivots: string[],     // array of 3–6 pivot strings
                        // format: "YEAR: Description of what happened and why it mattered"
                        // example: "1980: MS-DOS deal with IBM — within a year licensed to 70 companies"
  nearfail: string,     // one paragraph describing the closest the company came to dying
                        // must include: approximate year, specific cause, and how it was resolved
                        // this field makes companies feel real; do not skip it
  impact: string        // 2–3 sentence summary of the company's lasting cultural/industry impact
                        // write in present tense: "X is still...", "X's model defines..."
}
```

### Sector assignment notes
- **Software**: OS, enterprise software, databases, developer tools
- **Internet**: consumer internet, social media, e-commerce, streaming
- **Telecom**: phone networks, mobile carriers, networking equipment
- **EV-Robotics**: electric vehicles, rockets, humanoid robots, autonomous vehicles
- **Semiconductors**: chip design (fabless), chip manufacturing (foundries), contract electronics manufacturing

Some companies span multiple sectors (Sony touches Internet, Telecom, and EV-adjacent). Assign to the sector that defines their historical importance, not their current revenue mix.

---

## `sectorEvents{}`

Powers the swim-lane view. Keyed by sector string, each value is an array of event objects sorted roughly by year (sorting is done at render time so order doesn't strictly matter, but chronological order makes the data easier to read).

```js
sectorEvents = {
  "Telecom": [
    {
      company: string,  // must exactly match a name in companies[] — case sensitive
      year: number,     // the specific year of the event
      type: string,     // one of: "founded" | "product" | "pivot" | "crisis"
      title: string,    // short label shown above the event dot on hover, max ~50 chars
      detail: string    // 1–3 sentence description shown in the tooltip
                        // should explain why this event mattered, not just what happened
    },
    ...
  ],
  "Internet": [...],
  ...
}
```

### Event type guide

| Type | Color | Use for |
|---|---|---|
| `founded` | green | Company formation, legal incorporation, or public launch |
| `product` | blue | Major product launch, technology milestone, or market expansion |
| `pivot` | amber | Strategic shift, acquisition, leadership change, IPO, or business model change |
| `crisis` | red | Near-bankruptcy, major legal/regulatory action, scandal, catastrophic product failure |

### Coverage targets
- Minimum 6 events per company in the swim-lane view
- Target 10–12 events for major companies (Apple, Microsoft, Google, TSMC, etc.)
- At least one `founded` event per company
- At least one `crisis` event per company if one exists historically
- Events should be spaced across the company's lifetime, not clustered

---

## `sectorBands{}`

Macro historical forces shown as background band overlays in the swim-lane view. Keyed by sector string.

```js
sectorBands = {
  "Telecom": [
    {
      ys: number,       // band start year (inclusive)
      ye: number,       // band end year (inclusive)
      label: string,    // short label shown in the band tab at the bottom, max ~30 chars
      color: string,    // hex color — use the sector's accent color or a semantically appropriate color
                        // crisis/disruption events: use red (#E24B4A) or dark amber
                        // growth/boom events: use the sector's primary color
                        // regulatory/political events: use purple (#7F77DD)
      detail: string    // 2–3 sentences shown in tooltip — explain the macro force and
                        // which companies / sub-sectors were most affected
    },
    ...
  ],
  ...
}
```

### Band design notes
- 3–5 bands per sector is the right density — too few and the context is missing; too many and the background becomes noise
- Bands should not cover the entire timeline — they mark specific historical episodes, not permanent conditions
- When two bands overlap in years, they will both render; use different colors so they're visually distinguishable
- Band width on screen = `(ye - ys) * PX_PER_YEAR` pixels — narrow bands (<5 years) may not display their label tab legibly; consider widening the date range slightly or using a shorter label

---

## `logos{}`

A lookup table mapping company names to short letter-mark abbreviations displayed in the logo mark UI element.

```js
logos = {
  "CompanyName": "ABBR",  // 1–4 characters
  ...
}
```

### Guidelines
- 1–2 character marks are best (G for Google, N for Netflix)
- For Japanese companies, a single kanji character looks great (任 for Nintendo, 日 for Hitachi)
- If a company name has a well-known abbreviation, use it (IBM, NEC, NTT, AWS)
- The fallback if a company is not in `logos` is the first two characters of the name uppercased — so only add entries that differ from this default
- Keep it under 4 characters — longer marks overflow the logo mark box

---

## Adding a new sector

If adding a new sector (e.g. "AI", "Korea"):

1. Add entries to `companies[]` for the new companies
2. Add a new key to `sectorEvents{}` with events for those companies
3. Add a new key to `sectorBands{}` with macro forces for that sector
4. Add a CSS block in the `<style>` section for the sector color palette:
   ```css
   .sc-NewSector{--sc-border:#HEX;--sc-bg:#HEX;--sc-dot:#HEX;--sc-logo-bg:#HEX;--sc-logo-color:#HEX}
   ```
5. Add a filter button in the HTML toolbar
6. Add the sector to the `sectorColors` and `sectorLabels` objects in `renderSectorLane()`
7. Add a `.sp-NewSector.active` CSS rule for the sector picker pill
