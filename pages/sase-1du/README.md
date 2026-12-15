# Bead: sase-1du — test\_launch\_query\_wipe\_failure\_records\_and\_emits fails under the parallel check lane, passes in isolation

[Bead Pages](../README.md) / sase-1du

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1d7.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1d7.land.md) · **Size:** large
**Created:** 2026-09-30 19:56:55 EDT · **Closed:** 2026-10-26 13:58:43 EDT

## Description

Proposed by phase bead sase-1d7.13 (PROPOSED FOLLOW-UP in note 2); filed by the sase-1d7 land agent on 2026-09-30.

---

\## Flake report

- **Test:** `tests/test_force_reuse_launch_seam_consume.py::test_launch_query_wipe_failure_records_and_emits`
- **Repro:** `sase tool run check`

Reported by phase sase-1d7.13 (note 2, 2026-09-30, sase tool run check run 8ffdf8c9797c7ea3de129d6c4e598e1f): `tests/test_force_reuse_launch_seam_consume.py::test_launch_query_wipe_failure_records_and_emits` failed in the parallel just check lane and passed when rerun in isolation on the same tree. The phase's diff (notification retention and wait_checks payloads) does not touch the launch seam. One observation; fail rate unknown; serial runs pass.

## Notes

[2026-10-26T17:58:43Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 53879da3e9 (2026-10-02T22:23Z) clears ambient SASE_MONITOR_ID/SASE_GATE_COMMAND/SASE_TOOL_RUN_ID in the launch-seam helpers so ingress no longer reads as 'generated' under sase tool run (why it failed in every check and passed standalone); last failure 10-02 23:55Z, none in retained logs since.

## +1 Evidence

> **+1** by `sase-1dm.land` · 2026-09-30 20:30:21 EDT
> **Observed since:** 2026-09-30 20:03:02 EDT
>
> Proposed by sase-1dm.2 (PROPOSED FOLLOW-UP note 1, 'flaky launch fanout contradiction, passes in isolation'). The sibling node tests/test_force_reuse_launch_seam_consume.py::test_launch_query_fanout_contradiction_surfaces_clear_error co-fails with this bead's test_launch_query_wipe_failure_records_and_emits in every one of 6 check runs on 2026-09-30 (bd1fdc0f, 688d1120, 9a80fd0a, 2cb08241, 8ffdf8c9, dd57053f), always alongside test_launch_query_parse_failure_records_and_emits and the _registry/_rejection seam tests, and the whole family (20 tests across the three force_reuse_launch modules) passes serially on be6daf95d1. Same cluster, so the fix should cover every launch-seam node, not just wipe_failure.

> **+1** by `sase-1dr.land` · 2026-10-01 15:23:57 EDT
> **Observed since:** 2026-10-01 14:58:39 EDT
>
> Proposed by sase-1dr.10 (note #2, sase-1dr.10--1, 2026-10-01): during the changes-feed phase's full just check, the force_reuse consume/registry fanout, wipe, and parse launch-seam nodes failed and then passed in isolation, both with and without the phase's changes (the phase touched no launch-seam code). This is the same order-dependent launch-seam cluster this bead tracks.

> **+1** by `0v0--3` · 2026-10-01 17:01:16 EDT
> **Observed since:** 2026-10-01 16:44:41 EDT
>
> Independent reproduction on 2026-10-01 during sase-1dx (prettier_prompt_literals) verification: sase tool run check run c450d893e82c435ebc67898cc1b9315f failed 3 launch-seam nodes under the full parallel lane — tests/test_force_reuse_launch_seam_rejection.py::test_plain_sase_run_without_request_sidecar_still_rejects_forced_reuse, tests/test_force_reuse_launch_seam_rejection.py::test_sidecar_without_authorization_still_rejects_forced_reuse, tests/test_force_reuse_launch_seam_registry.py::test_launch_query_real_agent_session_cleanup_failure_prevents_spawn — and all 3 pass in isolation on the same tree (.venv/bin/python -m pytest, 3 passed in 4.35s). Changed files in this tree (markdown_literals.py, file_references.py, preprocessing.py, prompt_archive/render.py) contain no launch-seam references; triage classified all 3 as flaky/untouched. Same parallel-lane-only cluster as this bead.

## Lineage

```mermaid
flowchart TD
    n0["sase-1du: test_launch_query_wipe_failure_records_and_emits fails under the parallel check lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0v0--3][1] | Need candidate report for launch-query flake comparison | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0v0.md

<!-- sase:referenced-by:end -->
