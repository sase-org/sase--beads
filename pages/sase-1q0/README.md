# Bead: sase-1q0 — Footprint bump microbenchmark repeatedly exceeds its two-microsecond CI budget

[Bead Pages](../README.md) / sase-1q0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ou.6.land--3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md) · **Size:** large
**Created:** 2026-10-30 03:50:33 EDT · **Closed:** 2026-11-17 11:04:02 EST

## Description

Found by sase-1ou.6.land--3 while auditing the post-repair scheduled Full CI runs 40976564464 (f94ad24a4a) and 41011050293 (20dc76bd09). Both contain the Files repair but this failure is independent. Exact excerpts: file:explicit:26a0e166c4b017177f87eabb. All-status exact/semantic searches and past-week task sweep found no duplicate; reviewed active epics and found no demonstrated causal owner. Determine whether actual bump overhead or the benchmark/coverage environment explains the repeatable version-sensitive failure. Keep the two-microsecond assertion and inspect production counter hot path before changing the test. The causal Footprint epic sase-1p1 is already closed; no active causal owner found.

---

\## CI failure

- **Node:** `tests/footprint/test_tui.py::test_bump_microbench_stays_within_two_microseconds`

The node fails in Python3.12 and3.14 on both post-Files-repair scheduled runs: first run 6.393us and2.171us; second run again fails both (3.14 2.392us). Python3.13 does not report it. Current byte-identical Footprint source passes locally, so supported CI environment/performance differences need investigation; no same-environment random flake rate is claimed.

## Notes

[2026-11-17T16:04:02Z · 1dg] Backlog triage: fixed by ddefc625e0 (2026-10-31) and 9c4cebea98 (2026-11-08, thread-CPU-time microbench under contention); no bump_microbench failure in the last three scheduled Full runs.

## +1 Evidence

> **+1** by `ce` · 2026-11-04 17:41:26 EST
> **Observed since:** 2026-11-04 15:35:16 EST
>
> Independent recurrence during approved Codex parser implementation on HEAD 34b09fa219b5e4fd07f5d1e45166c4d40431b426, ToolRun da5474658f5a1ca37b10d0d7f368379d; 59979 passed, 9 failed, 32 skipped. test_bump_microbench_stays_within_two_microseconds measured 2.633us in the full lane and 2.255us in the first focused rerun. It passed with the original Codex parser and again with the exact authored parser restored. No Footprint source was changed.
>
> **References:** file:explicit:3727ef9b3441f725f36d89a4

> **+1** by `sase-1qz.6.1.land` · 2026-11-06 11:26:54 EST
> **Observed since:** 2026-11-06 11:04:31 EST
>
> Landing triage of PROPOSED FOLLOW-UP from sase-1qz.6.1.1 note #2 (2026-11-03, athena): escalated full test-scoped lane failed tests/footprint/test_tui.py::test_bump_microbench_stays_within_two_microseconds at 3.767us vs the 2us budget on a tree whose diff touched only hijack recovery (no Footprint code). Same node also noted on sase-1qz.3/4. Recorded by the sase-1qz.6.1 land agent.

> **+1** by `sase-1qz.land` · 2026-11-07 05:09:33 EST
> **Observed since:** 2026-11-07 04:20:06 EST
>
> Epic sase-1qz phase runs saw test_bump_microbench_stays_within_two_microseconds over its 2us cap three times: sase-1qz.3 (2.209us, 2026-11-03, after hijack settlement), sase-1qz.4 (2.265us under full-check load), sase-1qz.8 (2.019us on clean HEAD f163ba74c0). Each passed on retry; no hijack code is on the bump path.

## References

- file:explicit:26a0e166c4b017177f87eabb
- file:explicit:3727ef9b3441f725f36d89a4

## Lineage

```mermaid
flowchart TD
    n0["sase-1q0: Footprint bump microbenchmark repeatedly exceeds its two-microsecond CI budget [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:ce][1] | Confirm existing owners of footprint, publication policy, and sudo settlement verification failures | 1 |
| read-by | [agent:sase-1ou.6.land--3][2] | Verify current scope and evidence of the five highest-impact unowned recurring CI failures for the required successor plan | 2 |
| read-by | [agent:sase-1qz.3--2][3] | Need status of existing bump microbench tracker before recording follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.ce.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qz.3.md

<!-- sase:referenced-by:end -->
