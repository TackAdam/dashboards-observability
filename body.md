### Description

Fixes for the APM Services and Service overview pages. Each section below has its own before/after screenshots. Before is current `main`; after is this branch.

1. [Chart tooltips unreadable](#1-chart-tooltips-are-unreadable) (shared `PromQLLineChart`)
2. [Charts overflow when the left nav is pinned](#2-charts-overflow-when-the-left-nav-is-pinned) (shared `PromQLLineChart`)
3. [Services table slow / blank latency at long ranges](#3-services-table-held-up-by-the-latency-query-at-long-ranges)
4. [Tooltip acceptance matrix and the other APM charts](#4-tooltip-acceptance-matrix-and-the-other-apm-charts)
5. [Chart legend: full names, no pager](#5-chart-legend-full-names-no-pager)
6. [Metric cards resize with their container](#6-metric-cards-and-sparklines-resize-with-their-container)
7. [Tooltip pins the line you are hovering](#7-tooltip-pins-the-line-you-are-hovering)
8. [Service title stays on one line](#8-service-title-stays-on-one-line)

### 1. Chart tooltips are unreadable

First seen on Service › Overview, "Fault rate by operations". The ECharts tooltip had no positioning or confinement and a fixed `min-width`, so near the left edge it ran off the page with only the values visible.

- Flips to the side of the cursor with room and stays inside the chart.
- Long names wrap (max 3 lines); values are right-aligned and never wrap.
- Series that don't fit the chart height fold into "+N more" (top series by value first).
- Series names are HTML-escaped.
- Legend entries keep the distinguishing tail of long names (`…StreamLiveScoreboardUpdates`) with the full name on hover.
- Logic is in `shared/utils/chart_tooltip.ts`, so every chart using `PromQLLineChart` gets it with no per-page code.

Data is a synthetic service with 12 operations and 70–110 character names. Measured against the viewport, the tooltip started up to 694px off the left edge before and is always inside its chart after.

| Before | After |
| --- | --- |
| <img width="600" alt="1before_fault_first_1280" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/chart-tooltip/1before_fault_first_1280.png" /><br>First point, 1280px | <img width="600" alt="1after_fault_first_1280" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/chart-tooltip/1after_fault_first_1280.png" /><br>First point, 1280px |
| <img width="600" alt="2before_fault_last_1440" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/chart-tooltip/2before_fault_last_1440.png" /><br>Last point, 1440px | <img width="600" alt="2after_fault_last_1440" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/chart-tooltip/2after_fault_last_1440.png" /><br>Last point, 1440px |
| <img width="600" alt="3before_many_series" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/chart-tooltip/3before_many_series.png" /><br>Top 10 (11 series) | <img width="600" alt="3after_many_series" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/chart-tooltip/3after_many_series.png" /><br>Top 3 plus "+8 more", inside the chart |

### 2. Charts overflow when the left nav is pinned

ECharts sets a fixed pixel width on its inner element, which became the panel's min-content, so the row could not shrink when the nav was pinned. `contain: inline-size` on the chart container fixes it.

| Before | After |
| --- | --- |
| <img width="600" alt="4before_nav_pinned_1100" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/chart-tooltip/4before_nav_pinned_1100.png" /><br>1100px viewport, nav pinned: document 1284px, right column cut off | <img width="600" alt="4after_nav_pinned_1100" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/chart-tooltip/4after_nav_pinned_1100.png" /><br>Same: document 1100px, both columns visible |

### 3. Services table held up by the latency query at long ranges

A 30-day HAR of the Services page showed the filter **is** pushed into every query (all scoped to the searched services), but at 30d the scoped queries took 5–9.5s and the P99 `histogram_quantile` queries failed with 503 "No Living connections". Because the hook reported one combined loading state, the whole table waited for the slowest query, and one 503 left latency as "-" with a "metrics could not be loaded" banner.

- The latency percentile query (the heaviest) now starts after throughput / failure settle instead of alongside them.
- A 503 on the latency queries is retried once.
- The table waits for the core metrics only (`isCoreLoading`); the latency cell shows a spinner until its value arrives (`isLatencyLoading`) instead of "-".
- An adjusted latency range filter is not applied while latency is still loading (no row has a value yet, so every row would have been dropped and the empty state shown); covered by a regression test.

The slow and failing latency queries are simulated by intercepting the request in the browser (9s delay; first request answered with a 503). Local data is too small to be slow on its own.

| Before | After |
| --- | --- |
| <img width="600" alt="5before_latency_slow" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/latency/5before_latency_slow.png" /><br>Latency query slow (4.5s in): table in loading state, latency "-" | <img width="600" alt="5after_latency_slow" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/latency/5after_latency_slow.png" /><br>Same moment: latency shows a spinner, rest of the table is ready |
| <img width="600" alt="6before_latency_503" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/latency/6before_latency_503.png" /><br>One 503 on latency: "-" and a "metrics could not be loaded" banner | <img width="600" alt="6after_latency_503" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/latency/6after_latency_503.png" /><br>Retried once: latency values load, no banner |

### 4. Tooltip acceptance matrix and the other APM charts

The SLO budget-remaining chart, the SLO burn-rate chart and the Services SLO sparkline had the default ECharts tooltip, which can clip at the chart edge. They now share the same confined, flipping, wrapping options (`confinedTooltipOptions`) as the PromQL line chart, and burn-rate tier names are HTML-escaped. The metric card and table sparklines have tooltips disabled, so nothing changes there.

Browser check on "Fault rate by operations", hovering the first and last data point: **32 of 32 cases pass** (whole tooltip inside both its chart and the viewport).

| Width | Series | First / last point |
| --- | --- | --- |
| 1280px, 1440px | 1 operation (2 series), Top 3, Top 5, Top 10 (11 series) | pass / pass |
| 880px, 1040px (1280 / 1440 with a 400px side panel emulated) | same four | pass / pass |

| 1 operation, 1280px (first point) | Top 5, side panel emulated (last point) |
| --- | --- |
| <img width="600" alt="7after_one_series_first_1280.png" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/matrix/7after_one_series_first_1280.png" /> | <img width="600" alt="7after_top5_last_assistant_open.png" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/matrix/7after_top5_last_assistant_open.png" /> |

### 5. Chart legend: full names, no pager

The legend on "Fault rate by operations" was an ECharts scroll legend: a "1/6" pager with names cut off, so you could not tell which line was which operation. It is replaced by an HTML legend under the plot (`shared/components/chart_legend.tsx`), used by `PromQLLineChart`:

- Every series name is listed in full, wrapping at path separators, with the full name as the entry's tooltip. No pager.
- Fixed maximum height (112px); beyond it the legend scrolls inside that height. It sits outside the chart canvas, so it never reduces the plot: the plot canvas measured 300px before and after.
- Hover highlights the line; click isolates it, click again restores; shift-click adds or removes a series from the isolated set. Hidden entries are struck through. Entries are buttons (keyboard focus, `aria-pressed`); a single series renders as plain text, since there is nothing to toggle.
- The ECharts legend component is kept hidden only for its selection state, so the synced crosshair still skips hidden series.

| Before | After |
| --- | --- |
| <img width="600" alt="8before_legend_top10" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/legend/8before_legend_top10.png" /><br>Top 10: "1/6" pager, names cut off | <img width="600" alt="8after_legend_top10" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/legend/8after_legend_top10.png" /><br>Top 10: every name in full, scrolls inside 112px |

| Hover | Click (isolate) | Shift-click (add a series) |
| --- | --- | --- |
| <img width="380" alt="9after_legend_hover" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/legend/9after_legend_hover.png" /> | <img width="380" alt="9after_legend_isolate" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/legend/9after_legend_isolate.png" /> | <img width="380" alt="9after_legend_shift_add" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/legend/9after_legend_shift_add.png" /> |

Checked in the browser with 10 and 13 legend entries (long names): no pager, every entry reachable. 20 series is covered by a component test (20 entries, names over 60 characters, each with its full name as the title).

### 6. Metric cards and sparklines resize with their container

The five metric cards on the Service overview (Throughput, Fault rate, Error rate, Availability, Latency) and the table sparklines only resized on a *window* resize. Pinning or unpinning the left nav changes their container without a window resize, so their ECharts canvas kept its old width until a refresh: measured **257px canvas in a 217px card**, with the Latency card's canvas past the right edge of the page (the customer's "charts stop resizing and spill off the right").

A shared `useChartResize` hook (`shared/hooks/use_chart_resize.ts`) now resizes on window resize and on container resize (`ResizeObserver`, at most once per frame), and re-binds when the chart element mounts (these charts only render once data has loaded). The card's chart container also clips a stale canvas.

Audit with no reload: each service tab (Overview, Operations, Dependencies, Infrastructure) resized 1920 → 1440 → 1280 → 1024 → 1920 and also 1536, 1152, 900, 768 (about 100% and 125% browser zoom), with the nav collapsed and pinned: no horizontal scroll and no chart off-screen, and every line chart followed its container. After pinning the nav, canvases out of step with their container: 5 of 10 on the overview before, 0 of 10 after.

| Before (nav pinned, 1440px) | After |
| --- | --- |
| <img width="600" alt="10before_cards_nav_pinned" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/resize/10before_cards_nav_pinned.png" /><br>Card width 219px, canvas 257px | <img width="600" alt="10after_cards_nav_pinned" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/resize/10after_cards_nav_pinned.png" /><br>Card width 219px, canvas 217px |

### 7. Tooltip pins the line you are hovering

"Fault rate by operations" is a top-N chart (`topk(3)` per step), so each timestamp has only 4 samples (top 3 plus overall) out of 13 series; one series had samples at 19 of 46 timestamps. Its line is drawn straight across the gaps, so hovering it where it had no sample showed a tooltip that did not list it.

The series the pointer is on is now always listed first, in bold. With no sample at that time its value is interpolated between its neighbouring samples and shown as `≈ 95.24%`, with a footnote saying so. The pinned row survives the "+N more" folding.

| Before | After |
| --- | --- |
| <img width="600" alt="11before_hovered_line_missing" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/pin/11before_hovered_line_missing.png" /><br>Pointer on the blue line; tooltip lists purple, yellow, orange and overall | <img width="600" alt="11after_hovered_line_pinned" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/pin/11after_hovered_line_pinned.png" /><br>Pointer on the Health line: `Health ≈ 95.24%` pinned first, with the footnote |

The legend under charts shorter than 220px (the 160px infrastructure cards) uses a 56px maximum height instead of 112px.

### 8. Service title stays on one line

With the Ask AI panel open (a narrower content area) and a long service name, the title wrapped onto many lines. The title is the page header's last breadcrumb, and the header's time picker never shrinks, so the title absorbed all the squeeze. Measured with an 80-character name: **3 lines at 1280px, 5 at 1040px, 10 at 880px**.

- The title (`ServiceTitle` in `shared/components/service_header.tsx`) stays on one line, truncates with an ellipsis and shows the full name on hover. It is capped to the space the header actually has, because OSD's header wrappers size themselves to their content (an uncapped `nowrap` title pushed the controls off the page).
- Under 1100px of page header width (`useHeaderWidth`) the time picker narrows to 240px: no "Show dates" link, icon-only Refresh. The title keeps at least 120px and the picker and settings button stay on screen.
- The Ask AI panel is not installed on the test stack, so a narrower content area is emulated with narrower viewports: 1440 / 1280 are the ticket's widths, 1040 / 880 stand in for them with the panel open.

Checked with names of 14, 40 and 80 characters at 1440, 1280, 1040, 960, 880 and 768px: always one line, controls on screen, no page overflow.

| Before | After |
| --- | --- |
| <img width="600" alt="12before_title_1440" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/header/12before_title_1440.png" /><br>1440px: 2 lines | <img width="600" alt="12after_title_1440" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/header/12after_title_1440.png" /><br>1440px: one line, ellipsis |
| <img width="600" alt="12before_title_1280" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/header/12before_title_1280.png" /><br>1280px: 3 lines | <img width="600" alt="12after_title_1280" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/header/12after_title_1280.png" /><br>1280px: one line, ellipsis |
| <img width="600" alt="12before_title_1040" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/header/12before_title_1040.png" /><br>1040px (panel open at 1440): 5 lines | <img width="600" alt="12after_title_1040" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/header/12after_title_1040.png" /><br>1040px: one line, compact picker |
| <img width="600" alt="12before_title_880" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/header/12before_title_880.png" /><br>880px (panel open at 1280): 10 lines | <img width="600" alt="12after_title_880" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/header/12after_title_880.png" /><br>880px: one line, compact picker |

### Not covered
- The assistant panel is not installed on the test stack: it is emulated by narrowing the viewport 400px. 20+ series cannot occur on these charts (Top N is at most 10, plus "overall"), so that case is unit-tested only. The SLO charts are covered by option-level unit tests, not the browser (no SLOs on the test stack).
- The Infrastructure tab uses the same `PromQLLineChart`, so it gets the tooltip, legend, pinning and resize changes, but it is not screenshotted: the test stack has no infrastructure metrics.
- The service-page 3 / 2 / 1 column breakpoints are not implemented (the chart rows stay two across; nothing overflows at 1024px or wider).
- The service header collapses by narrowing the time picker, not into an overflow menu (this OUI version has no quick-select-only picker). The OSD core header is unchanged, so other apps' pages behave as before.
- Charts outside the APM pages (Logs, Traces, Metrics, dashboard panels, alerting, Event Analytics) are not changed.
- Query cost itself at very long ranges on large catalogs (the scoped queries are still heavy at 30d); section 3 only stops it blocking the rest of the page and handles a transient 503.
- Searches matching more than ~75 services still fall back to unscoped queries (name list over 1200 characters); not changed here.

### Issues Resolved
N/A (UX fundamentals: "Charts can't be read"; Services page slow at long ranges)

### Check List
- [x] New functionality includes testing.
  - [x] All tests pass, including unit test, integration test and doctest
- [ ] New functionality has been documented.
  - [ ] New functionality has javadoc added
  - [ ] New functionality has user manual doc added
- [x] Commits are signed per the DCO using --signoff

Notes for reviewers:
- No changelog entry: release notes in this repo are drafted from PR labels (this PR is labelled `bug`).
- Formatting: the lint job lints every changed file in full, and `slo_burn_rate_chart.tsx`, `slo_budget_remaining_chart.tsx` and `promql_metric_card.tsx` already failed prettier on `main`, so `eslint --fix` reformatted a few lines in them (parentheses around a `??`, `useMemo` argument layout, a JSX conditional). Those hunks are formatting only.

By submitting this pull request, I confirm that my contribution is made under the terms of the Apache 2.0 license.
For more information on following Developer Certificate of Origin and signing off your commits, please check [here](https://github.com/opensearch-project/OpenSearch/blob/main/CONTRIBUTING.md#developer-certificate-of-origin).
