# Bead: sase-1nq — GC-policy and Statistics tests inherit diagnostic environment flags

[Bead Pages](../README.md) / sase-1nq

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1n6.5.1.5.2.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1n6.5.1.5.2.1.land.md) · **Size:** small
**Created:** 2026-10-23 18:19:26 EDT · **Closed:** 2026-10-24 02:40:03 EDT

## Description

Proposing bead: sase-1n6.5.1.5.2.1.2 note 12 (also sase-1nn.3/.4/.6 and sase-1no.2). Scope three nodes: tests/ace/tui/util/test_gc_policy.py::test_freeze_happens_once (3 collections vs 2), ::test_census_off_by_default (emits a census), tests/ace/tui/test_statistics_perf.py::test_populated_perf_renderable_covers_every_panel (expects SASE_TUI_PERF off). Root cause: default-behavior tests consume inherited diagnostic flags without pinning them. Make fixtures explicitly establish the intended defaults while retaining opt-in tests; do not disable production diagnostics. Verify under both enabled and unset caller environments and run sase tool run check. Evidence includes complete failing and passing logs and SHA. Existing import budget task sase-1ic is a separate failure. Searches across ci/flake/all tasks, last-week sweep and active-epic inspection found no semantic owner for this environment-isolation gap.

---

\## CI failure

- **Node:** `tests/ace/tui/util/test_gc_policy.py::test_census_off_by_default`

Deterministic environment contrast on unchanged clean HEAD: setting SASE_TUI_GC_CENSUS=1 and SASE_TUI_PERF=1 fails all three nodes; unsetting both passes all three. Archived independent check 63ce16272c90ed2e5dca334ffbf86a98 has the identical assertions.

## Notes

[2026-10-24T06:40:03Z · sase-1nn.8.land] Same ambient-diagnostics defect as sase-1np, resolved by 43314db7ad from sase-1nn.8.1. Independent landing verification at 102c6ee847: three named tests pass with PERF/CENSUS/TRACE=1 and again with all unset. All opt-in diagnostics remain supported. Parent phase check 22cc107c066ed25a957aaadbe1d95651 reports no new failures. Evidence file:explicit:8e0989eee98b211b259bfe9b.

## References

- file:explicit:15c7ad369468dbc665ab8141

## Lineage

```mermaid
flowchart TD
    n0["sase-1nq: GC-policy and Statistics tests inherit diagnostic environment flags [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1om.6--2][1] | Check whether this task tracks the clean-base Statistics render-context failure | 1 |
| read-by | [agent:sase-1ou.1][2] | find sase-1nq fix commit for fixed-at | 2 |
| read-by | [agent:toobig-8g.publication_revision_repair.0][3] | Need to compare the new statistics rendering failure against recent diagnostic-environment test work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1om.6.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8g.publication_revision_repair.0/README.md

<!-- sase:referenced-by:end -->
