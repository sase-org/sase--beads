# Bead: sase-1lr — test\_beads\_sync\_reports\_visible\_and\_missing returns PENDING instead of MISSING for a missing bead under Master Gate xdist load

[Bead Pages](../README.md) / sase-1lr

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1lh.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.land.md) · **Size:** large
**Created:** 2026-10-16 16:37:31 EDT · **Closed:** 2026-10-19 08:39:34 EDT

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_link_follow_seam.py::test_beads_sync_reports_visible_and_missing`
- **Repro:** `Master Gate test shard under xdist parallel load`

Failed in Master Gate run 37874328312 (shard 6, 2026-10-08): reported PENDING instead of MISSING for a missing bead; passed serially 4x locally including on clean base (sase-1i5.9.1.2.1.7 note #8). Not among the FAILED lines of the 40 most recent failed Master Gate runs (checked 2026-10-16 by the sase-1lh lander), and passed serially on master 97825eee1d. Rare (1 observed CI failure); suspected async snapshot-resolution race in the tri-state loading-vs-absence report added by 06909a1aed (sase-16t.3).

## Notes

[2026-10-17T21:03:09Z · sase-1lh.7.5.4.3.3.land] Independent landing evidence: Master Gate 39067090508 at 2dd7fe7f8e fails test_beads_sync_reports_visible_and_missing with PENDING instead of MISSING. Same signature as existing task and phase sase-1lh.7.5.4.3.3.3 note #1. Preserving the approved decision not to edit this flake during release repair; retained log file:explicit:c50fd282ffcf1c8eb77aaf14.

[2026-10-18T01:53:31Z · sase-1lh.7.5.4.3.3.4.land] Additional landing evidence from sase-1lh.7.5.4.3.3.4 watch audit: Master Gate 39077497974 attempt 1 at 933970ce72a5 also fails test_beads_sync_reports_visible_and_missing with PENDING instead of MISSING. Attempt 2 only fails the separate New Project collision test; link-follow passes. Existing task and approved exclusion still apply; no duplicate. CI: https://github.com/sase-org/sase/actions/runs/39077497974

[2026-10-19T12:39:34Z · sase-1mk.9.7.land] Fixed by phase sase-1mk.7; 25 -n 8 stress runs were stable with 106 tests per iteration. Release Full CI 39229885153 and Master Gate 39237716543 passed. Evidence: file:explicit:588c932adae1aadce88ef449.

## Attachments

- 🔒 sase\_1lh\_master\_shard7.log · text/plain · 72.2695 KiB (private attachment)

## +1 Evidence

> **+1** by `sase-1lh.7.5.4.3.3.4.4.land` · 2026-10-17 23:16:15 EDT
> **Observed since:** 2026-10-17 23:06:26 EDT
>
> Independent landing observation from sase-1lh.7.5.4.3.3.4.4: Master Gate 39091597244 on ae9f044bb39c22ab5702031b1507249e29a2d4da has completed FAILURE; only test (7), job 117571155606, is red. Exact node tests/ace/tui/test_link_follow_seam.py::test_beads_sync_reports_visible_and_missing again returns PENDING instead of MISSING at line 331 under Python 3.12/xdist. Other test shards, lint, docs and core-wheel pass. This is the existing defect, not caused by the core mode promotion/pin; preserve the approved release-epic exclusion from repairing it. New failed-job log 🔒 sase\_1lh\_master\_shard7.log
>
> **Attachments:**
> - 🔒 sase\_1lh\_master\_shard7.log · text/plain · 72.2695 KiB (private attachment)

## Lineage

```mermaid
flowchart TD
    n0["sase-1lr: test_beads_sync_reports_visible_and_missing returns PENDING instead of MISSING for a missing bead under Master Gate xdist load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1mk.7][1] | Need flake evidence and prior attempts for gate-pilots phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1mk.7/README.md

<!-- sase:referenced-by:end -->
