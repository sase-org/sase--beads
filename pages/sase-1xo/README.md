# Bead: sase-1xo — Dead-supervisor sweep applies its 1,000-row limit before it filters to monitors

[Bead Pages](../README.md) / sase-1xo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xe.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.land.md) · **Size:** medium
**Created:** 2026-12-12 20:57:10 EST

## Description

\## Bug

- **Location:** `src/sase/monitor/store.py::_reconciliation_project_records; sase-core crates/sase_core/src/agent_scan/index/selection.rs`

select_records puts active_limit in the SQL LIMIT, and record_matches_selection drops non-monitors afterwards. On a host with more than 1,000 active rows (athena has about 23,000), a dead monitor outside that window is never seen by the sweep.

Old or dismissed monitors are settled only by sase monitor list, a lane start, or a stop. Filter to monitors in SQL before the limit.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xo: Dead-supervisor sweep applies its 1,000-row limit before it filters to monitors [ready]"]
```
