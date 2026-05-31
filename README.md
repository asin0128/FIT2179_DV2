# Premium or Perish — Australian Cinema 2007–2032

A single-page data visualisation tracing the Australian cinema industry's response to the rise of streaming, built for Monash University FIT2179 Data Visualisation 2.

**Thesis:** How four chains are betting on luxury to survive the streaming era — twenty-five years of Australian cinema in twelve charts.

## Quick start

This project loads Vega-Lite specs via `fetch()`, so opening `index.html` directly via `file://` will fail because of browser CORS. Run it through any local static server:

```bash
# from the repo root:
python3 -m http.server 8000
# then open http://localhost:8000

# or with Node:
npx serve .

# or push to GitHub Pages and let it serve from there
```

Vega, Vega-Lite and Vega-Embed are vendored locally in `lib/` so the project runs offline. If you'd prefer to load them from a CDN, replace the three `<script>` tags at the top of `index.html`.

## Repo structure

```
cinema-viz/
├── index.html                        # main page
├── README.md                         # this file
Vega-Lite specs
│
├── css/
│   └── style.css                     # editorial / cinema-magazine styling
│
├── js/
│   └── main.js                       # embeds charts, wires year-range brush
│
├── lib/                              # vendored Vega libraries (offline-ready)
│   ├── vega.min.js
│   ├── vega-lite.min.js
│   └── vega-embed.min.js
│
├── data/
│   └── australia-states.geojson      # simplified state polygons for chart 3
│
└── vega/                             # all twelve Vega-Lite specs
    ├── 01-inverse-stream.vl.json     # admissions vs SVOD subs (hero)
    ├── 02-lifecycle.vl.json          # industry life-cycle position
    ├── 03-choropleth.vl.json         # MAP A — state choropleth + symbols
    ├── 04-metro-maps.vl.json         # MAP B — Sydney/Melbourne point maps
    ├── 05-bump-chart.vl.json         # market share rank trajectories
    ├── 06-format-matrix.vl.json      # chain × premium format custom matrix
    ├── 07-connected-scatter.vl.json  # ticket price × admissions trajectory
    ├── 08-revenue-stream.vl.json     # revenue composition stack
    ├── 09-demographics.vl.json       # age band revenue + per-visit spend
    ├── 10-top-films.vl.json          # top films lollipop
    ├── 11-forecast.vl.json           # revenue 2008-2032 with forecast band
    └── 12-quadrant.vl.json           # volatility × growth quadrant
```

## Narrative structure

Four acts, twelve charts:

| Act | Title | Charts |
|-----|-------|--------|
| 1   | The Fall            | 1 (inverse stream), 2 (life-cycle) |
| 2   | The Battlefield     | 3 (national map), 4 (metro maps), 5 (bump chart) |
| 3   | The Premium Pivot   | 6 (format matrix), 7 (connected scatter), 8 (revenue stream) |
| 4   | The Future          | 9 (demographics), 10 (top films), 11 (forecast), 12 (quadrant) |

## Data sources

- **IBISWorld J5513** — *Cinemas in Australia*, November 2025. Revenue, market share, demographic and cost-structure data.
- **OpenStreetMap (Overpass API)** — cinema point locations via `amenity=cinema`, Australia, queried May 2026.
- **Screen Australia** — annual box office reports and admissions, 2010–2024.
- **Telsyte** — Australian SVOD subscriber estimates, June 2025.

Some quantitative figures (per-visit spend, average ticket price, individual film grosses) are estimated from publicly reported revenue and admissions data; these are flagged in chart captions.

## Munzner What/Why/How rationale

**What.** Two-source data: IBISWorld industry economics (time series, market share panel, cross-sectional segmentations) combined with OSM point geometry (cinema locations).

**Why.** The reader's tasks: *understand* a structural industry decline, *compare* competitive dynamics across chains and time, *locate* cinemas geographically, *identify* the strategic response (premiumisation), *project* the industry's near-term trajectory.

**How.** Idiom choices mapped to tasks:
- Time series → divergent stream graph (chart 1), stacked area (8), forecast line (11).
- Spatial distribution → choropleth + proportional symbols (3), point map (4).
- Competitive dynamics → bump chart (5).
- Categorical comparison → custom format matrix (6), grouped bars (9), lollipop (10).
- Bivariate trajectory → connected scatter (7).
- Positional comparison → life-cycle slopegraph (2), 2×2 quadrant (12).

Channels are chosen with attention to perceptual rank: position (most accurate) carries the primary message in every chart; colour hue encodes category only; colour luminance carries ordered choropleth values; size encodes additional quantitative dimensions where layered overlays demand them.

This rewrites every file in `vega/` with shared design tokens (palette, typography, axis styling) applied.

## Style guide

- **Background:** cream paper `#F5F1E8`
- **Anchor:** burgundy `#7B1E1E` (cinema curtain)
- **Accent:** gold `#C9A961` (premium signifier, reserved)
- **Threat colour:** teal `#2A9D8F` (SVOD / streaming)
- **Display type:** Fraunces (variable serif)
- **Body type:** DM Sans
- **Mono / metadata:** JetBrains Mono

## Authorship

Aditya · Monash University · Bachelor of Computer Science (Data Science and Analytics)
Submitted for FIT2179 Data Visualisation 2, Semester 1 2026.

## Acknowledgements

AI assistance (Anthropic Claude) used for drafting prose, debugging Vega-Lite specs, and code review, per Monash Learn HQ generative AI policy. All design, data sourcing, and editorial decisions remain my own.

## Licence

(IBISWorld, OpenStreetMap, Screen Australia).
