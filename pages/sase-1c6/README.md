# Bead: sase-1c6 — resolve\_cli\_reference file ref lookup reloads full artifact-file index per call (~1.2s each)

[Bead Pages](../README.md) / sase-1c6

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0tn--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0tn.md) · **Size:** medium
**Created:** 2026-09-28 13:47:41 EDT

## Description

\## Bug

- **Location:** `src/sase/artifact_cli/references.py::_find_file_record` via resolve_cli_reference

Repro: run sase artifact doctor on the sase project (~24k-row artifact-file index, ~180 file refs); each file:<source>:<digest> ref costs ~1.2s because the full index is reloaded and converted per call, ~150s total. Measured during plan:202609/artifact_link_backfill_reconcile_timeout.md profiling; out of scope for timeout fix.

Impact: interactive sase artifact doctor spends ~150s on sase project; slows any bulk file-ref resolution.

---

\## Bug

- **Location:** `src/sase/artifact_cli/references.py::_find_file_record`

Run sase artifact doctor on sase project; observe ~1.2s per file ref from full index reload

## Lineage

```mermaid
flowchart TD
    n0["sase-1c6: resolve_cli_reference file ref lookup reloads full artifact-file index per call (~1.2s each) [ready]"]
```
