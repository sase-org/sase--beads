# Bead: sase-t6 — test\_snapshot\_includes\_live\_config\_token\_refresh\_threads flakes under the full parallel lane

[Bead Pages](../README.md) / sase-t6

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +6
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-sp.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-sp.land/README.md) · **Size:** large
**Created:** 2026-08-24 15:51:14 EDT · **Closed:** 2026-11-27 10:09:14 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1vf][1] | Same live config-token refresh thread subsystem; sase-t6 is the leak detector's thread-snapshot self-test flake, a different node |
| related | [bead:sase-1vg][2] | sase-t6 flakes on the detector's own refresh-thread snapshot test; this task is pilot tests leaving that thread alive |
| related | [bead:sase-1vl][3] | Same test file and loaded-lane flake class; sase-t6 is a different node (thread-count snapshot), so merge only if a shared root is shown |
| related | [bead:sase-j7][4] | Global-state leaking between tests is sase-j7's root-cause domain, and this node is that epic's own leak detector; the single observation does not prove the same root cause |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1vf/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1vg/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1vl/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md

<!-- sase:links:end -->

## Description

Reported by epic phase `sase-sp.6` as a PROPOSED FOLLOW-UP during the sase-sp landing.
The phase ran a full `just test` on its combined tree (36779 passed, 13 skipped) under
heavy host contention — 27m48s wall clock with many concurrent SASE agent workspaces
live on this machine — and exactly this node failed. An immediate isolated rerun on the
same tree passed.

The subsystem is unrelated to that phase's diff: the phase touched finalizer deferral
adjudication, telemetry, and docs, while this node asserts that the global-state leak
detector's snapshot includes live-config token-refresh threads. That is thread-count
state, which is order- and timing-sensitive under pytest's parallel `-n` lane.

Confirmed still passing in isolation on master at ad9ed74af during the sase-sp landing
turn (1 passed in 2.26s), so the failure is intermittent rather than a standing break.
Serial reproduction has not been attempted; a single full-lane observation is all the
evidence there is.

---

\## Flake report

- **Test:** `tests/test_global_state_leak_detector.py::test_snapshot_includes_live_config_token_refresh_threads`
- **Repro:** `.venv/bin/python -m pytest tests/test_global_state_leak_detector.py::test_snapshot_includes_live_config_token_refresh_threads -q`

Failed once in a full just test run (36779 passed, 13 skipped, 27m48s wall clock under heavy multi-agent host contention) during sase-sp.6 verification on 2026-08-24. Passed immediately in isolation on the same tree, and again in isolation on master at ad9ed74af. Fail rate 1/3 observations; not reproduced serially.

## Notes

[2026-11-20T18:37:09Z · sase-1tz.3.1.land] Supplementary (sase-1tz.3.1 land agent): sase-1tz.3.1.2 (swap_repro) note #6 also hit test_snapshot_includes_live_config_token_refresh_threads in its escalated full lane (62291 passed, 2 failed), and it passed in isolation. That is the same epic as the existing +1 from sase-1tz.3.1.5--1, so this is a note rather than a second +1. sase-1tz.3.1.5 (f9b8800341) also landed a test-only hold-until-release fix in tests/_global_state_leak_detector_fingerprints.py.

[2026-11-27T15:09:14Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: f9b8800341 (2026-11-20T16:00Z, sase-1tz.3.1.5) fixed this exact node in tests/_global_state_leak_detector_fingerprints.py:68: the dummy refresh thread now holds until release (hold.wait() with no timeout) and the start wait is 5s, so the snapshot can no longer miss it. The node's last failure record is 11-20T15:43Z, with 0 failures in the 143 full-lane records since the fix.

## +1 Evidence

> **+1** by `sase-ti.land` · 2026-08-25 11:19:25 EDT
> **Observed since:** 2026-08-25 10:50:13 EDT
>
> Independent reproduction from epic sase-ti landing: phase bead sase-ti.6 recorded this node failing under its full 'just check' lane (which had escalated to the full suite) at HEAD ~9c164528e on 2026-08-25, then passing on immediate direct rerun. Confirmed still green in isolation today on master 1a96ea92b during the sase-ti land turn: tests/test_global_state_leak_detector.py -q -> 19 passed in 5.16s. Same node, same full-parallel-lane-only mechanism as the original sase-sp.6 report; still not reproducible serially.

> **+1** by `0f8` · 2026-08-27 15:35:59 EDT
> **Observed since:** 2026-08-27 14:32:16 EDT
>
> Observed independently during approved plan 202608/tale_gate_followup_subset_branches.md verification on 2026-08-27. just check escalated to the full suite via core-identity-changed and failed tests/test_global_state_leak_detector.py::test_snapshot_includes_live_config_token_refresh_threads; an immediate isolated rerun on the same tree passed: .venv/bin/python -m pytest tests/test_global_state_leak_detector.py::test_snapshot_includes_live_config_token_refresh_threads -q -> 1 passed in 2.33s. The local diff touched gate-shell follow-up parsing/settlement and gate-shell tests, not global-state leak detector code. Turn-local fail/pass observations: 1 full-lane failure, 1 direct isolation pass; serial reproduction not attempted.

> **+1** by `sase-zs.land` · 2026-09-13 07:39:04 EDT
> **Observed since:** 2026-09-13 07:33:35 EDT
>
> Independent reproduction proposed by epic phase sase-zs.7 (PROPOSED FOLLOW-UP, recorded here by the sase-zs land agent). During sase-zs.7 verification on 2026-09-12 ~11:57 EDT, just check passed all pre-test stages and its full scoped pytest lane failed only tests/test_global_state_leak_detector.py::test_snapshot_includes_live_config_token_refresh_threads, which passed on an immediate isolated rerun on the same tree. The phase's diff touched SDD remote clone admission and agent-runner setup release paths, not leak-detector code. Node is already listed in tests/reproducible_flake_baseline.txt. Same full-parallel-lane-only mechanism as the sase-sp.6 and sase-ti.6 reports; serial reproduction not attempted.

> **+1** by `sase-14n.land` · 2026-09-21 14:26:50 EDT
> **Observed since:** 2026-09-21 13:33:31 EDT
>
> Proposed by sase-14n.11 (PROPOSED FOLLOW-UP #1), relayed by the sase-14n land agent: on 2026-09-20 the recorded check run 3865ea76dfdcbd04e659b85a6b347220 (just check, 44235 passed in the scoped lane) failed test_snapshot_includes_live_config_token_refresh_threads under parallel host load, and the node passed when rerun focused on the same tree. The phase diff (doctor model-advisory pools) does not touch token-refresh code.

> **+1** by `sase-19x.land` · 2026-09-26 14:29:56 EDT
> **Observed since:** 2026-09-26 14:14:08 EDT
>
> Proposed by sase-19x.4 note #3: test_snapshot_includes_live_config_token_refresh_threads failed under full parallel load and passed alone on unchanged tree; same node and load pattern.

> **+1** by `sase-1tz.3.1.5--1` · 2026-11-20 10:38:03 EST
> **Observed since:** 2026-11-20 10:31:57 EST
>
> Independent reproduction on 2026-11-20 during sase-1tz.3.1.5 just check (tool run f01ca08dea2b0fe528cd1660068f0c20, monitor ta55z2xz2qa9). Escalated full scoped lane: 2 failed / 62288 passed / 18 skipped in 1442s. Node tests/test_global_state_leak_detector.py::test_snapshot_includes_live_config_token_refresh_threads failed with AssertionError at tests/_global_state_leak_detector_fingerprints.py:84: _live_config_token_refresh_threads() was nonempty, then capture_process_snapshot() omitted sase.config.core._live_config_token_refresh_threads from snap.globals. Dummy thread hold.wait(timeout=30.0) can expire while the snapshot walk exceeds 30s under load (same run had a leak-snapshot test at 133s). Phase diff is prebuild miss/error split only; locator_paths untouched (triage touched=false). Same full-parallel-lane-only node as this task; already in tests/reproducible_flake_baseline.txt. This run classified NEW because tool-run triage matches flake baseline by failure signature, not node id.

## Lineage

```mermaid
flowchart TD
    n0["sase-t6: test_snapshot_includes_live_config_token_refresh_threads flakes under the full parallel lane [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1s7.5--3][1] | Need whether token-refresh snapshot flake bead owns this poisoning | 1 |
| read-by | [agent:sase-1tz.3.1.2][2] | Check whether tasks already track the two unrelated check failures seen in swap_repro's just check | 1 |
| read-by | [agent:sase-1tz.3.1.land][3] | Check whether sase-1tz.3.1 phases already corroborated this flake | 1 |
| read-by | [agent:sase-1vb.3][4] | Check whether the live config token refresh thread leak is already owned and review its relevant scope | 1 |
| read-by | [agent:sase-1vb.land][5] | Check whether intermittent refresh-thread leak and test_getter_never_starts_thread_after_warmup belong to this report | 1 |
| read-by | [agent:sase-1vd.land][6] | Need the candidate report to judge duplicates of sase-1vd follow-ups | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1s7.5.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.3.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.3.1.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vb.3/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vb.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vd.land/README.md

<!-- sase:referenced-by:end -->
