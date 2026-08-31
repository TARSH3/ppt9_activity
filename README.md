# PPT9 Activity — PropertyIQ: A 20-Minute Data Visualization Sprint

**Course:** Visualization of Data, Understanding and Interpretation (UE24CS342AA9)
**Dataset:** Melbourne Housing Snapshot (Kaggle) — auto-generates synthetic stand-in if CSV absent

## Overview
A 20-minute sprint covering the full visualization workflow: understand context → choose right chart → choose right format → separate content from design → tell the story.

## Tasks Completed
| Part | Description |
|---|---|
| Part 1 — Context | Identified audience (investment fund), classified exploratory vs explanatory work, defined client question |
| Part 2.1 — Bar Chart | `barh` for average price by region — category comparison, horizontal for long labels |
| Part 2.2 — Scatter Plot | `scatter(Landsize, Price)` — relationship between two continuous variables |
| Part 2.3 — Histogram | `hist(Price, bins=30)` — distribution of a single continuous variable |
| Part 3 — Formats | Saved as PNG (lossless, 41.5 KB) and JPEG (lossy, 62.2 KB); explained why PNG is correct for charts |
| Part 4 — Content vs Design | Proved that restyling does not change `region_avg` data; explained why separation enables safe designer collaboration |
| Part 5 — Big Idea | One-sentence client opening; answered 3 self-check questions |

## Key Principles Applied
- Chart type selection from a purpose-driven framework (compare/trend/relationship/distribution/proportion)
- **PNG** over JPEG for charts (lossless, no artifacts on sharp edges and text)
- **Content** (data, axes, chart type) is independent of **Design** (colors, fonts, themes)
- The Big Idea: one sentence that expresses the point, why it matters, and what's at stake

## Files
- `ppt9-activity.ipynb` — Completed activity notebook
- `ppt9-demo.ipynb` — Lecture demo notebook
