### Description

Three fixes: the same service showing contradicting fault / error numbers on different pages, error messages that leave the user stuck with no cause or next step, and loading and empty states that look broken. Each section has its own before/after screenshots. Before is current `main`; after is this branch. Stacks on #3018 (merged).

1. [One definition of server error rate and client error rate on every tab](#1-one-definition-of-server-error-rate-and-client-error-rate-on-every-tab)
2. [Errors say what failed, the likely cause and the next step](#2-errors-say-what-failed-the-likely-cause-and-the-next-step)
3. [Loading and empty states](#3-loading-and-empty-states)
4. [Follow-ups from the review of #3018](#4-follow-ups-from-the-review-of-3018)

### 1. One definition of server error rate and client error rate on every tab

The same service over the same window showed different "failure" numbers on different pages, and Operations showed an "Error rate" of 0% next to low availability. The same measure was computed three ways, and the names ("Failure rate", "Fault rate", "Error rate") overlapped:

| Place | Before | Now |
| --- | --- | --- |
| Top list "Fault rate" | 5xx / requests, ratio of sums | **Server error rate** (same query: this is the definition) |
| Catalog "Failure rate" | (4xx + 5xx) / requests | **Server error rate** (5xx / requests), same query as the top list |
| Overview "Fault rate (5xx)" card | average of per-step ratios (moves on refresh) | headline is the window ratio of sums, same as above; the sparkline and trend stay per-step |
| Operations / Dependencies | Error rate (4xx) and Availability only | **Server error rate (5xx)** column next to **Client error rate (4xx)** |

- **Server error rate = 5xx / requests, client error rate = 4xx / requests**, as a ratio of sums over the selected window; availability = 100% − server error rate (client errors do not reduce it). The server error rate is what the data calls a fault; the tooltip says so ("also called a fault").
- The names are the HTTP class names (5xx Server Error, 4xx Client Error), so they need no AWS vocabulary, and "Client error rate" cannot be read as "the service has no errors" when availability is low.
- Labels and info tooltips come from one module (`common/metric_definitions.ts`) and are used on the catalog column and filter, top lists, Overview cards, Operations / Dependencies columns and filters, service map and chart titles. "Failure rate" and "Failure ratio" are retired; the SLO strip "Aggregate error ratio" is "Aggregate SLO miss rate" (it is an SLI ratio, not 5xx).
- **One colour per measure** in every chart that shows either: server error red, client error yellow, server error listed first. The Dependencies chart used its own series names and rendered blue and green; it now uses the shared ones.
- A query that failed shows "-" in the Operations / Dependencies tables, never a false 0%.

**Same service (`weather-agent`), same window, measured in the browser before this change:** top list 4.04%, catalog "Failure rate" 9.6% (4xx + 5xx), Overview card 2.33%, Operations: no server error column. After the change, the same widgets read 4.19% / 4.2% / 4.19% / 4.17% (the Operations row is a single operation; the small differences are seconds of live data).

| Before | After |
| --- | --- |
| <img width="600" alt="b_1_services" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/defs/b_1_services.png" /><br>Top list 4.04% vs catalog "Failure rate" 9.6% | <img width="600" alt="a2_1_services" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/defs/a2_1_services.png" /><br>Top list and catalog both "Server error rate"; filter renamed |
| <img width="600" alt="b_2_overview_kpis" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/defs/b_2_overview_kpis.png" /><br>Cards: "Avg" of steps, Fault 2.33% | <img width="600" alt="a_2_overview_kpis" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/defs/a_2_overview_kpis.png" /><br>Cards: "Selected range", server error 4.19%, definition tooltips |
| <img width="600" alt="b_3_operations" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/defs/b_3_operations.png" /><br>Operations: Error rate and Availability only, no fault column | <img width="600" alt="a2_3_operations" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/defs/a2_3_operations.png" /><br>Server error rate (5xx) next to Client error rate (4xx); chart colours match; filters renamed |

Dependencies chart, one colour per measure:

<img width="800" alt="a2_4_dependencies" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/defs/a2_4_dependencies.png" />

**Dependencies table:** the column widths already added up to 100% before the server error column was added, so on a wide window the new column got no width and disappeared, and the client error cell wrapped "0.00%" letter by letter. Every column now has a width, rate values stay on one line, and the two new headers wrap instead of clipping on narrow tables (regression test checks all eight columns carry a width).

| Wide window (2000px) | Narrow (1280px) |
| --- | --- |
| <img width="600" alt="a3_deps_table_2000" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/defs/a3_deps_table_2000.png" /> | <img width="600" alt="a3_deps_table_1280" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/defs/a3_deps_table_1280.png" /> |

The "after" screenshots of the catalog and Operations use a synthetic service with server errors so the wording and colours are visible (numbers move with live data); the Overview "after" shows the earlier capture of the same cards.

**Needs sign-off:** the earlier proposal for this work was "Fault rate" and "Error rate" (fault = 5xx, error = 4xx). This PR uses "Server error rate" and "Client error rate" instead, because "Error rate" beside low availability read as "no errors" and "fault" is AWS wording; the data and queries are unchanged, and all labels are in one module if the wording changes again. The catalog number also changes from 4xx + 5xx to 5xx only, so a service with many 4xx now shows a lower catalog rate than before.

### 2. Errors say what failed, the likely cause and the next step

One error state (`shared/components/apm_error_state.tsx`, classifier in `common/apm_errors.ts`) replaces "Error loading services, verify your configuration setup under APM settings" and the raw backend message as a headline. It shows what failed in plain words, the likely cause when it can be told apart, next steps as buttons (Open APM settings, Retry, View query, Copy details) and the raw message only behind "Show details". Used on Services, Operations, Dependencies and the topology map.

Causes are classified from the shapes a live stack returns (checked with real failing requests):

| Backend response | Likely cause shown | Actions |
| --- | --- | --- |
| 404 `Data Source Error: Saved object [data-source/<id>] not found` | the data source behind the dataset is gone, or the dataset points to an old endpoint after a switch | Open APM settings, Retry |
| 404 `INDEX_NOT_FOUND` (index named) | the index does not exist: wrong pattern or deleted | Open APM settings, Retry |
| 400 `SyntaxCheckException` (`<-- HERE`) | the engine rejected the query at the quoted part (the part is extracted) | View query (when known), Open APM settings, Retry |
| 502 / 503, `No Living connections`, connection refused | the data source is not responding | Retry, Open APM settings |
| 401 / 403, `security_exception` | no permission; ask an administrator | Retry |
| 408 / 504, timed out | the data source took too long; shorten the range | Retry, Open APM settings |
| anything else | cause unknown; retry or send the details to support | Retry, Open APM settings |

The failures below are replayed against the real UI by returning the captured backend responses (no local config was changed).

| Before | After |
| --- | --- |
| <img width="600" alt="b_data_source_missing" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/errors/b_data_source_missing.png" /><br>Deleted data source: vague title, "Not Found" | <img width="600" alt="a_data_source_missing" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/errors/a_data_source_missing.png" /><br>Plain headline, likely cause, Open APM settings / Retry / Copy details |
| <img width="600" alt="b_index_not_found" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/errors/b_index_not_found.png" /><br>Missing index: same vague title | <img width="600" alt="a_index_not_found" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/errors/a_index_not_found.png" /><br>Names the missing index |
| <img width="600" alt="b_bad_query" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/errors/b_bad_query.png" /><br>Rejected query: "Bad Request" | <img width="600" alt="a_bad_query" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/errors/a_bad_query.png" /><br>Quotes the part of the query the engine rejected |
| <img width="600" alt="b_connection" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/errors/b_connection.png" /><br>Unreachable data source: "Service Unavailable" | <img width="600" alt="a_connection" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/errors/a_connection.png" /><br>Says the data source is not responding; Retry first |

Raw message behind "Show details":

<img width="800" alt="a_data_source_missing_details" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/errors/a_data_source_missing_details.png" />

The Operations tab error ("Couldn't load operations") uses the same component. The Traces "An error occurred while executing the query" screen is Explore's, not this plugin's, so it is not changed here.

### 3. Loading and empty states

Panels showed a bare spinner that never ended, and an expanded operation with no requests showed "No data available" in every chart.

- **Skeletons in the shape of the content** (chart, table rows, list, KPI) replace the spinners: the "Top … by server error rate" lists, charts, KPI cards and tables (`shared/components/loading_states.tsx`).
- **After 10 s** a panel says it is still loading and offers **Retry**; **after 30 s** it switches to the error state from section 2 (cause: the data source took too long; Retry). Tables keep their content and show a banner above it. The thresholds are constants (`use_loading_phase.ts`, eng to confirm). A timeout is a message, not an abort: if the data arrives later it is shown.
- **An expanded operation or dependency with no requests in the window** shows one message that says why ("No requests for this operation in the selected time range … Try a longer time range") instead of three "No data available" charts. It is not shown when the metrics failed to load (that is an error, not an empty window). A single empty chart says "No data in this time range".
- **Partial results**: panels load independently, so each shows as it arrives (the latency column already loads separately, section 1 of #3018).

The slow and hung data source is simulated by holding the PromQL requests in the browser (nothing answers); the empty row is simulated by returning empty results.

| Before | After |
| --- | --- |
| <img width="600" alt="b_1_loading_4s" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/loading/b_1_loading_4s.png" /><br>Top lists: a bare spinner | <img width="600" alt="a_1_loading_4s" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/loading/a_1_loading_4s.png" /><br>Skeletons in the shape of the list and table |
| <img width="600" alt="b_2_loading_12s" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/loading/b_2_loading_12s.png" /><br>12 s: the same spinner, no explanation | <img width="600" alt="a_2_loading_12s" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/loading/a_2_loading_12s.png" /><br>12 s: "Still loading…" with Retry; the table says so too |
| <img width="600" alt="b_3_loading_33s" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/loading/b_3_loading_33s.png" /><br>33 s: still spinning | <img width="600" alt="a_3_loading_33s" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/loading/a_3_loading_33s.png" /><br>33 s: error state with the likely cause, Retry and details |
| <img width="600" alt="b_4_empty_operation" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/loading/b_4_empty_operation.png" /><br>Expanded operation: "No data available" three times | <img width="600" alt="a_4_empty_operation" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/loading/a_4_empty_operation.png" /><br>One message that says why the row is empty |

**Follow-up in OpenSearch-Dashboards (not in this PR):** the trace view that shows "Loading trace…" on a blank page after opening a correlated span lives in Discover › Traces (core). It needs the same treatment there: a trace-waterfall skeleton instead of the blank page, a still-loading notice with Retry after about 10 s, and the error state after about 30 s. The shared pieces here (`useLoadingPhase`, the skeletons and the timeout copy) are small and can be copied or moved to a shared package when that work is picked up.

### 4. Follow-ups from the review of #3018

- The compact header's Refresh button had no accessible name (its label was hidden with `display: none`). The label is now visually hidden, so screen readers still announce "Refresh".
- The latency filter now keeps applying with the previous values while latency reloads, and is skipped only while no row has a value yet, so the Latency chip and the table agree.

### Not covered
- Loading states were checked locally at 15 minutes with a simulated hung data source; the 15-hour and 7-day ranges (where slow loads are real) still need a check on a larger dataset.
- There is no Cancel button: a request cannot be aborted from these hooks yet, so the slow notice offers Retry only.
- No changelog entry: release notes in this repo are drafted from PR labels.
- The catalog shows only the server error rate (no client error column), so both measures appear side by side on Overview, Operations and Dependencies.
- **Follow-up (separate repo):** the topology node donut tooltip ("% faults (5xx)", "% errors (4xx)") and its accessibility labels come from the `@osd/apm-topology` package in OpenSearch-Dashboards, so they still use the old wording until that package is updated.
- "Open APM settings" is offered where the page can open the settings (Services, topology map); Operations and Dependencies offer Retry and Copy details.
- Counts above come from a local stack; the Traces screen belongs to Explore.

### Issues Resolved
N/A (UX fundamentals: contradicting fault / error numbers; errors leave the user stuck)

### Check List
- [x] New functionality includes testing.
  - [x] All tests pass, including unit test, integration test and doctest
- [ ] New functionality has been documented.
  - [ ] New functionality has javadoc added
  - [ ] New functionality has user manual doc added
- [x] Commits are signed per the DCO using --signoff

Notes for reviewers:
- Lint: the lint job lints every changed file in full; `eslint` is clean on all 31 changed files.

By submitting this pull request, I confirm that my contribution is made under the terms of the Apache 2.0 license.
For more information on following Developer Certificate of Origin and signing off your commits, please check [here](https://github.com/opensearch-project/OpenSearch/blob/main/CONTRIBUTING.md#developer-certificate-of-origin).
