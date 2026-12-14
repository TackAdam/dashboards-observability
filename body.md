### Description

Two layout problems on the shared APM time-series chart (`PromQLLineChart`), first seen on Service › Overview, "Fault rate by operations".

- **Tooltip unreadable.** The ECharts tooltip had no positioning or confinement and a fixed `min-width`, so near the left edge it ran off the page with only the values visible. Now it flips to the side of the cursor with room and stays inside the chart; long names wrap (max 3 lines) with right-aligned values; series that don't fit the chart height fold into "+N more" (top series by value first); names are HTML-escaped. Legend entries keep the distinguishing tail of long names (`…StreamLiveScoreboardUpdates`) with the full name on hover. Logic is in `shared/utils/chart_tooltip.ts`.
- **Charts overflow when the left nav is pinned.** ECharts sets a fixed pixel width on its inner element, which became the panel's min-content so the row could not shrink. `contain: inline-size` on the chart container fixes it.

Both live in the shared component, so every chart that uses it picks them up with no per-page code. Queries, links and saved state are untouched.

Not covered: the "assistant panel open" width and a 20+ series browser run (20+ series is unit-tested only); the legacy non-PromQL charts.

### Issues Resolved

N/A (UX fundamentals: "Charts can't be read")

## Screenshot

Before is current `main`, after is this branch. Data is a synthetic service with 12 operations and 70–110 character names. Tooltips measured against viewport: before up to 694px off the left edge; after always inside the chart.

| Before | After |
| --- | --- |
| <img width="600" alt="1before_fault_first_1280.png" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/chart-tooltip/1before_fault_first_1280.png" /> | <img width="600" alt="1after_fault_first_1280.png" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/chart-tooltip/1after_fault_first_1280.png" /> |
| <img width="600" alt="2before_fault_last_1440.png" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/chart-tooltip/2before_fault_last_1440.png" /> | <img width="600" alt="2after_fault_last_1440.png" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/chart-tooltip/2after_fault_last_1440.png" /> |
| <img width="600" alt="3before_many_series.png" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/chart-tooltip/3before_many_series.png" /> | <img width="600" alt="3after_many_series.png" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/chart-tooltip/3after_many_series.png" /> |
| <img width="600" alt="4before_nav_pinned_1100.png" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/chart-tooltip/4before_nav_pinned_1100.png" /> | <img width="600" alt="4after_nav_pinned_1100.png" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/chart-tooltip/4after_nav_pinned_1100.png" /> |

1 = first point at 1280px, 2 = last point at 1440px, 3 = Top 10 (11 series), 4 = nav pinned at 1100px (document 1284px in a 1100px viewport before; 1100px after).

### Check List
- [x] New functionality includes testing (`chart_tooltip.test.ts`; APM suite passes)
- [x] Commits are signed per the DCO using `--signoff`
