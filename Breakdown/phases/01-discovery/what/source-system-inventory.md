---
feature_id: FD-0008
title: "Source-system inventory"
design_status: investigating
owner: ""
branch: ""
architecture_refs: []
depends_on: []
---

# Source-system inventory

<!-- summary:start · generated from the metadata above by New Feature and `python -m tools.design index`; edit the metadata, not this table -->
| Field | Value |
|---|---|
| **Feature ID** | `FD-0008` |
| **Design status** | <kbd>investigating</kbd> |
| **Owner** | *not set* |
| **Branch** | *not set* |
| **Architecture references** | *none yet* |
<!-- summary:end -->

The independent systems a city typically runs. Representative ownership, not a verified map of
Orlando's internal software.

| System | Holds | Schema (planned) | Real or synthetic |
|---|---|---|---|
| GIS | Roads, pipes, manholes | `public` | Real |
| Pavement management | Inspections, forecasts | `src_pavement` | |
| Asset management (CMMS) | Equipment, work orders | `src_cmms` | |
| Utility operations | Devices, readings, alarms | `src_iot` | |
| Finance | Estimates, expenditures | `src_finance` | |
| Capital planning | Projects, schedules, costs | `src_capital` | |
| Customer service | Complaints, requests | `src_service_requests` | |
| Wastewater risk | Condition, risk, failure | `src_ww_risk` | |

Synthetic schemas must follow the data-provenance rules in CLAUDE.md (separate schema,
`source_system` starting with `synthetic_`); creating any schema needs approval.

## Open questions

- 
