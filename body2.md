### Description

Two fixes: the same service showing contradicting fault / error numbers on different pages, and error messages that leave the user stuck with no cause or next step. Each section has its own before/after screenshots. Before is current `main`; after is this branch. Stacks on #3018 (merged).

1. [One definition of fault rate and error rate on every tab](#1-one-definition-of-fault-rate-and-error-rate-on-every-tab)
2. [Errors say what failed, the likely cause and the next step](#2-errors-say-what-failed-the-likely-cause-and-the-next-step)
3. [Follow-ups from the review of #3018](#3-follow-ups-from-the-review-of-3018)

### 1. One definition of fault rate and error rate on every tab

The same service over the same window showed different "failure" numbers on different pages, and Operations showed Error rate 0% next to low availability. The same measure was computed three ways:

| Place | Before | Now |
| --- | --- | --- |
| Top list "Fault rate" | 5xx / requests, ratio of sums | unchanged: this is the definition |
| Catalog "Failure rate" | (4xx + 5xx) / requests | **Fault rate** (5xx / requests), same query as the top list |
| Overview "Fault rate (5xx)" card | average of per-step ratios (moves on refresh) | headline is the window ratio of sums, same as above; the sparkline and trend stay per-step |
| Operations / Dependencies | Error rate (4xx) and Availability only | **Fault rate (5xx)** column next to Error rate (4xx) |

- **Fault rate = 5xx / requests, error rate = 4xx / requests**, as a ratio of sums over the selected window; availability = 100% − fault rate (client errors do not reduce it).
- Labels, info tooltips and colours (fault red, error amber) come from one module (`common/metric_definitions.ts`); the catalog column and filter ("Failure rate", "Failure ratio") are now "Fault rate", and the SLO strip "Aggregate error ratio" is "Aggregate SLO miss rate" (it is an SLI ratio, not 5xx).
- A query that failed shows "-" in the Operations / Dependencies tables, never a false 0%.
- The "Faults and Errors" chart is "Fault rate and error rate" with the same colours.
- Service map labels use the same casing.

**Same service (`weather-agent`), same window, measured in the browser:**

| | Top list | Catalog | Overview card | Operations |
| --- | --- | --- | --- | --- |
| Before | 4.04% | 9.6% ("Failure rate", 4xx + 5xx) | 2.33% | no fault column (error 5.57%, availability 96.0%) |
| After | 4.19% | 4.2% | 4.19% | 4.17% (single operation; a few seconds of data drift) |

| Before | After |
| --- | --- |
| <img width="600" alt="b_1_services" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/defs/b_1_services.png" /><br>Top list 4.04% vs catalog "Failure rate" 9.6% | <img width="600" alt="a_1_services" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/defs/a_1_services.png" /><br>Top list 4.19% and catalog "Fault rate" 4.2% |
| <img width="600" alt="b_2_overview_kpis" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/defs/b_2_overview_kpis.png" /><br>Cards: "Avg" of steps, Fault 2.33% | <img width="600" alt="a_2_overview_kpis" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/defs/a_2_overview_kpis.png" /><br>Cards: "Selected range", Fault 4.19%, with definition tooltips |
| <img width="600" alt="b_3_operations" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/defs/b_3_operations.png" /><br>Operations: Error rate 5.57% and Availability, no fault column | <img width="600" alt="a_3_operations" src="https://raw.githubusercontent.com/TackAdam/dashboards-observability/chart-tooltip-screenshots/defs/a_3_operations.png" /><br>Operations: Fault rate (5xx) next to Error rate (4xx); chart colours match |

**Needs PM sign-off:** the definition (fault = 5xx, error = 4xx) is the proposed definition; the catalog number changes from 4xx + 5xx to 5xx only, so a service with many 4xx now shows a lower catalog rate than before.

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

### 3. Follow-ups from the review of #3018

- The compact header's Refresh button had no accessible name (its label was hidden with `display: none`). The label is now visually hidden, so screen readers still announce "Refresh".
- The latency filter now keeps applying with the previous values while latency reloads, and is skipped only while no row has a value yet, so the Latency chip and the table agree.

### Not covered
- No changelog entry: release notes in this repo are drafted from PR labels.
- The catalog has no Error rate column (only Fault rate), so "show both on every tab" is met on Overview, Operations and Dependencies.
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
