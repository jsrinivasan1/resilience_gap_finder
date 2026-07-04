# Resilience Gap Finder

An interactive analytical tool that cross-references each economy's **high-hazard exposure** against its **adopted building-regulatory framework** — surfacing where physical risk is met with weak, absent, or unverified protection.

Built on the underlying data of the *Building Regulations Atlas (Global)*, it turns a country-lookup reference into a **risk-prioritization** instrument.

![Resilience Gap Finder](screenshots/tiles.png)

---

## What it does

- **Summary tiles** — one click each to filter the list: critical resilience gaps, elevated gaps, protection blind spots, and thermal-code gaps.
- **Exposure × Protection matrix** — every economy sits in one cell (hazard-exposure rows × regulatory-protection columns). The top-left corner (high hazard, no framework) is the danger zone. Click any cell to filter.
- **Ranked list** — economies sorted by a computed gap score, each showing its hazard badges, protection status, and gap tier.
- **Detail drawer** — click any economy for a plain-language read: the headline finding, what drives its exposure, the specific regulatory gap, urbanization stakes, and a recommended priority intervention.
- **Filters** — region, income group, hazard, and gap level, plus free-text search.

---

## How the gap is scored

**Exposure** counts an economy's *high (HIG)-rated structural hazards* — earthquake, river/urban/coastal flood, cyclone, tsunami, landslide, volcano, wildfire — from ThinkHazard! (GFDRR).

**Protection** reads adopted-framework signals:
- a **national building code applicable to all construction** (B-READY), and
- **legally adopted building-design and planning/control regulations** (GFDRR Sub-Saharan Africa Building Regulation for Resilience).

An economy is classified as a:

- **Gap** — structural exposure met by a weak or absent framework
- **Blind spot** — exposed, but no structural-framework source has assessed it
- **Thermal gap** — exposed to extreme heat without a unified energy code (Building Green)

> Signals are **indicative, not a legal audit**. A "no national code" finding (e.g. federal systems like the United States, where codes are set at state/local level) reflects what the source measures, not the absence of any building regulation.

---

## Data sources

- World Bank **B-READY** (Business Ready) 2025
- **GFDRR** Building Regulation for Resilience 2023–25
- **Building Green** 2025
- **ThinkHazard!** hazard ranking (GFDRR)
- World Bank Open Data 2024 (population, urbanization)

All country data is bundled in `countries.js` (152 economies).

---

## Running it

### Option A — the standalone file (no setup)

Open **`Resilience Gap Finder (standalone).html`** directly in any browser. It is fully self-contained (data + runtime inlined) and works offline.

### Option B — the source component

The tool is authored as a Design Component:

```
Resilience Gap Finder.dc.html   # template + logic
countries.js                    # window.ATLAS_COUNTRIES — the dataset
support.js                      # DC runtime (required by the .dc.html)
```

Serve the folder over any static HTTP server and open the `.dc.html`:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/Resilience%20Gap%20Finder.dc.html
```

(Opening the `.dc.html` from `file://` may be blocked by browser CORS rules — use the standalone file or a local server.)

---

## Repository structure

```
.
├── Resilience Gap Finder.dc.html          # source component (edit this)
├── Resilience Gap Finder (standalone).html # self-contained build (shareable)
├── countries.js                            # dataset (152 economies)
├── countries.json                          # dataset as raw JSON
├── support.js                              # DC runtime
├── screenshots/                            # preview images
└── README.md
```

---

## Editing the data

`countries.js` assigns `window.ATLAS_COUNTRIES`, an object keyed by ISO-3 code. Each entry looks like:

```js
"COL": {
  name: "Colombia",
  region: "Latin America & Caribbean",
  income: "Upper middle income",
  highlights: {
    hazards: ["Earthquake", "River flood", "Coastal flood", ...],
    reg_signals: { BR_001: 0, SSBRR_001: null, SSBRR_002: null, BG_001: "Unified BEC" },
    population: "...", urban_pct: "82.1%", urban_growth: "1.01%"
  },
  coverage: { bready: true, gfdrr: false, building_green: true }
}
```

After editing `countries.js`, rebuild the standalone file to redistribute it.

---

## License

Application code: your choice (e.g. MIT). Underlying datasets remain subject to the licenses of their respective World Bank / GFDRR sources.
