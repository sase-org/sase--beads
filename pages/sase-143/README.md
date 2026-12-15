# Bead: sase-143 — ToolRun retention never selects quarantined runs.sqlite.corrupt-\* stores, so they accumulate forever under sase\_home()/tools

[Bead Pages](../README.md) / sase-143

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-135.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-135.land/README.md) · **Size:** medium
**Created:** 2026-09-20 12:14:30 EDT · **Closed:** 2026-09-20 19:09:52 EDT

## Description

Proposed by phase bead sase-135.7 (epic sase-135, "Named tools and the foreground ToolRun ledger") as a PROPOSED FOLLOW-UP note; filed by the sase-135 land agent on 2026-09-20.

When the ToolRun store detects a corrupt SQLite database it quarantines the file by renaming it to `runs.sqlite.corrupt-*` under `sase_home()/tools/` and starts a fresh store. Nothing ever removes those quarantined files.

The epic's plan lists quarantined stores under retention, but the implementation in sase-core's `tool_run` retention only selects retained log files, event files, and projection rows. A quarantined store matches none of those selectors, so `sase disk reap` neither previews nor deletes one, and `sase disk list` accounts for the bytes without offering a way to reclaim them. Each corruption event therefore leaves a permanent copy of the whole store behind.

Remediation: extend retention selection in `../sase-core/crates/sase_core/src/tool_run/` to include quarantined stores under an explicit horizon, expose them through the existing preview/apply retention report so `sase disk reap` can show and reclaim them, and keep the honest physical-byte accounting DoD-9 requires. Per the Rust core backend boundary, the selection logic belongs in sase-core; `src/sase/core/disk_footprint_reap_tool_run.py` stays a thin adapter.

---

\## Bug

- **Location:** `../sase-core/crates/sase_core/src/tool_run/store.rs (retention selection); surfaced through src/sase/core/disk_footprint_reap_tool_run.py and src/sase/core/disk_footprint_inventory.py (owner tool_run_retention)`

Corrupt an isolated ToolRun store so the next sase tool command quarantines it (truncate or overwrite sase_home()/tools/runs.sqlite with garbage, then run 'sase tool runs'). Confirm a runs.sqlite.corrupt-* file now exists beside it. Run 'sase disk reap --owner tool_run_retention' (preview) and then apply: the quarantined file is never listed and never deleted, at any horizon.

Every ToolRun store corruption permanently leaks a full copy of the store. On a busy host the ledger reaches hundreds of MB, so repeated corruption silently consumes disk that the tool_run_retention owner reports but cannot reclaim.

## Notes

[2026-09-20T23:09:52Z · sase-14n.10] Fixed by phase sase-14n.10: sase-core retention now selects runs.sqlite.corrupt-* siblings older than the log_days horizon (age from filename quarantine nanos) as kind=quarantined_store through preview/apply, with young/unreadable bytes kept in retained_bytes. Verified: cargo test -p sase_core --lib tool_run:: 30 passed (2 new); pytest tests/tool/test_retention_files.py 3 passed (new reap preview+reclaim test: 64B reclaimed, live store intact); recorded just check 44230 passed, only failures the 2 pre-existing sase-13o queue_weight nodes.

## Lineage

```mermaid
flowchart TD
    n0["sase-143: ToolRun retention never selects quarantined runs.sqlite.corrupt-* stores, so they accumulate forever under sase_home()/tools [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-14n.15.land][1] | Parent epic readiness recheck | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md

<!-- sase:referenced-by:end -->
