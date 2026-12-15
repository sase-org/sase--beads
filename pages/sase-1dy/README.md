# Bead: sase-1dy — tool list last is nondeterministic for same-second runs; needs monotonic tie-break in sase-core

[Bead Pages](../README.md) / sase-1dy

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0uw](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0uw.md) · **Size:** small
**Created:** 2026-10-01 13:29:47 EDT

## Description

\## Bug

- **Location:** `sase-core tool list last ordering (whole-second created_ts, random run_id tie-break)`

Create several runs within one wall-clock second, then run tool list -j: the last entry for a tool varies run to run. tools/_smoke_tool_runs_cases_evidence.py typical_cohorts works around it with time.sleep(1.1).

Same-second cohort runs make last nondeterministic; the smoke harness needs a sleep workaround until ordering is monotonic.

## Lineage

```mermaid
flowchart TD
    n0["sase-1dy: tool list last is nondeterministic for same-second runs; needs monotonic tie-break in sase-core [ready]"]
```
