# Bead: sase-1rt — preview\_aggregate builds the artifact-link event snapshot twice, reading the outbox and durable roots twice per reconcile

[Bead Pages](../README.md) / sase-1rt

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.19m--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.19m.md) · **Size:** medium
**Created:** 2026-11-07 11:10:58 EST · **Closed:** 2026-11-21 13:29:48 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1vp][1] | preview_aggregate snapshot reuse landed; publish admission still rebuilds the snapshot |
| related | [bead:sase-1vq][2] | same reconcile path; this bead is interruptibility of first-store reduction |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1vp/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1vq/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/sdd/_artifact_link_store_aggregate.py:69 (preview_aggregate) + src/sase/sdd/_artifact_link_store_rows.py:247 (_load_store_truth_rows)`

`ArtifactLinkStore.preview_aggregate()` (`src/sase/sdd/_artifact_link_store_aggregate.py:69`) builds `self.artifact_link_event_snapshot(include_pending=True, strict=True, exclude_pending_event_ids=...)`, then immediately calls `self._load_store_truth_rows(include_pending=True, exclude_pending_event_ids=...)`, which builds a second, identical snapshot (`src/sase/sdd/_artifact_link_store_rows.py:247`). Every reconcile preview therefore scans every durable link-event root twice and parses the whole pending outbox twice.

Measured on athena while planning `plan:202611/artifact_link_backfill_timeouts.md` (sase, ~12.9k queued outbox rows): `store.preview_aggregate()` took 59 s and read the outbox 4 times. That plan's single-read pending snapshot (`pending_artifact_link_outbox_snapshot`) halves this to 2 outbox reads, but the duplicated snapshot build remains. One full outbox parse costs ~3.7-4.7 s for sase, and the durable-root scan is paid twice as well.

Suggested fix: let `_load_store_truth_rows` accept a prebuilt `event_snapshot` (or have `preview_aggregate` derive store-truth rows from the snapshot it already built). Then make sure `_authoritative_source_was_consulted_for_pass` and the strict/non-strict difference still see the same snapshot. Verify with a counting test on `_read_outbox_records_unlocked` (expect one read per preview) and re-time `preview_aggregate()` on the real sase store.


sase's hourly `artifact_link_backfill` reconcile/repair (37-59 s) is the chop's longest uninterruptible step once the outbox drain is fast. The chop now refuses to start reconcile without headroom, so a slow preview means sase's reconcile gets deferred more often. Interactive `sase artifact doctor --fix` and any other `preview_aggregate` / `rebuild_aggregate` caller pay the duplicate cost too.

## Notes

[2026-11-21T18:29:48Z · sase-1uu.land] Resolved by epic sase-1uu phase sase-1uu.1 (63e52a856e), which was told to close this but did not. The sase-1uu land agent verified it: preview_aggregate now passes its event_snapshot into _load_store_truth_rows (_artifact_link_store_aggregate.py), and _load_store_truth_rows / _load_sidecar_truth_rows accept a prebuilt snapshot. tests/sdd/test_artifact_link_snapshot_memo.py::test_preview_aggregate_uses_one_event_snapshot_and_keeps_all_row_sources asserts one artifact_link_event_snapshot call and one _read_outbox_records_unlocked read per preview, with legacy, bead, durable, and pending rows all present. sase-1uu.1 note #1 records the read-only local re-timing: 40.1 s to the cutover guard before the fix vs 16.3 s after.

## References

- [plan:202611/artifact\_link\_backfill\_timeouts.md](https://github.com/sase-org/sase--plans/blob/main/202611/artifact_link_backfill_timeouts.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1rt: preview_aggregate builds the artifact-link event snapshot twice, reading the outbox and durable roots twice per reconcile [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1hb--code][1] | Need whether closed double-snapshot bead already tracks admission reload cost | 1 |
| read-by | [agent:research.4a.mus][2] | research next-7 ranking: candidate detail | 1 |
| read-by | [agent:sase-1uu.1][3] | Need parent plan state and original task context to verify phase scope and landed work | 1 |
| read-by | [agent:sase-1uu.land][4] | Confirm the double-snapshot fix covers everything the task asked before closing it | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1hb.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1uu.1/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1uu.land/README.md

<!-- sase:referenced-by:end -->
