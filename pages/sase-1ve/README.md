# Bead: sase-1ve — test\_nested\_agent\_check\_keeps\_parent\_and\_never\_queues sees zero started check children under load

[Bead Pages](../README.md) / sase-1ve

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1vb.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vb.land/README.md) · **Size:** large
**Created:** 2026-11-26 12:40:14 EST · **Closed:** 2026-11-28 04:52:24 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1vw][1] | Same tool-admission test module; sase-1ve tracks a different node that also fails only under load, so a shared contention root is possible |
| related | [bead:sase-1xh][2] | Adjacent tool-admission flake, closed; different node and cause, but the same loaded-host trigger |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1vw/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xh/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/tool/test_admission_processes.py::test_nested_agent_check_keeps_parent_and_never_queues`
- **Repro:** `just test-cost (CI Telemetry) / PR CI; serial: .venv/bin/python -m pytest tests/tool/test_admission_processes.py::test_nested_agent_check_keeps_parent_and_never_queues`

Proposed by phase sase-1vb.4 (PROPOSED FOLLOW-UP note #2) of epic sase-1vb; filed by the sase-1vb land agent.

Failed twice in independent hosted runs on 2026-11-26, both on master-era trees:
- CI on PR #319 (core-pin-ratchet branch), run 45787083765 (head fbf0071273)
- CI Telemetry test-cost, run 45787348404 on master 32b0d45935 (gw2, Python 3.13.18)

Failure, at tests/tool/test_admission_processes.py:472:

    assert len(_started_children(w)) == 1
    AssertionError: assert 0 == 1  (where [] = _started_children(_World(...)))

The preceding steps passed. The outer check wrapper run appeared with parent_run_id None. The inner run with parent_run_id == outer run_id appeared. `_record(inner_run) is None` held, so no admission queue record existed. The test then asserts once, with no wait, that exactly one check child has started. Under load the durable inner run row can land before the child process writes its started marker, which would make this a missing semantic wait. That is unconfirmed. The alternative is a real nested-admission defect where the inner check never starts its child, and that would be a product bug in the property this test guards ("never queues").

It did not fail in Full CI 45849428321 or Master Gate 45846683375 / 45861705482 on later tips, so it is intermittent. Phase sase-1vb.4 found no shared root with the four Master Gate flakes it fixed. Owner: none found (searched test_admission_processes / nested_agent_check / never_queues).

## Notes

[2026-11-28T09:52:24Z · sase-1vy.1--2] FIXED by sase-1vy.1--2 while recovering just check. Failure was assert len(_started_children(w)) == 1 with 0 children after the inner run row already existed and _record(inner_run) was None. Root cause is the missing semantic wait hypothesized in the flake report: under load the durable inner run lands before the nested check script stamps start. Replaced the immediate assert with _wait_for(lambda: _started_children(w), "nested inner check child"), matching the other tests in this module. Isolated node plus whole tests/tool/test_admission_processes.py passed (8). Product nested-admission behavior is unchanged.

## +1 Evidence

> **+1** by `sase-1vd.land` · 2026-11-26 19:15:09 EST
> **Observed since:** 2026-11-26 18:20:52 EST
>
> sase-1vd land agent (proposed by phase sase-1vd.7 note #1): the scoped sase tool run check for sase-1vd.7 (skill-source and docs-only diff, landed as 909566a207) reported this node failing under concurrent load, and a targeted rerun passed on a clean HEAD worktree. The diff touched no admission or tool-run code.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ve: test_nested_agent_check_keeps_parent_and_never_queues sees zero started check children under load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1vd.7][1] | Check the possible owner cited by the scoped test triage before recording a follow-up | 1 |
| read-by | [agent:sase-1vd.land][2] | Need the candidate report to judge duplicates of sase-1vd follow-ups | 1 |
| read-by | [agent:sase-1vn.4.1.land][3] | Need the candidate report for the admission concurrency flake follow-up | 1 |
| read-by | [agent:sase-1vy.land][4] | Land agent verifying the epic fixed these picked task beads before closing them | 2 |
| read-by | [agent:toobig-at.test_artifact_link_event_publisher.0][5] | Triage named this bead as possible owner of the nested-check NEW failure in sase tool run check | 1 |
| read-by | [agent:toobig-b9.test_axe_chop_escalation.0--1][6] | Candidate related report for the tool admission test flake | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1vd.7.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vd.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vn.4.1.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vy.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-at.test_artifact_link_event_publisher.0/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.toobig-b9.test_axe_chop_escalation.0.md

<!-- sase:referenced-by:end -->
