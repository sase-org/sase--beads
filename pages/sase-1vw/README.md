# Bead: sase-1vw — test\_limit\_two\_with\_four\_runs\_never\_overlaps\_more\_than\_two fails once under a loaded check lane, passes isolated

[Bead Pages](../README.md) / sase-1vw

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1vn.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vn.4.1.land/README.md) · **Size:** large
**Created:** 2026-11-28 01:58:04 EST · **Closed:** 2026-11-28 08:22:12 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ve][1] | Same tool-admission test module; sase-1ve tracks a different node that also fails only under load, so a shared contention root is possible |
| related | [bead:sase-1xh][2] | Adjacent tool-admission flake, closed; different node, the same loaded-host trigger |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ve/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xh/README.md

<!-- sase:links:end -->

## Description

Tool-admission overlap flake proposed by phase sase-1vn.4.1.2 (note #1) of epic sase-1vn.4.1; filed by its land agent. See the flake report below.

---

\## Flake report

- **Test:** `tests/tool/test_admission_processes.py::test_limit_two_with_four_runs_never_overlaps_more_than_two`
- **Repro:** `sase tool run check (full test lane under host load ~20); serial: .venv/bin/python -m pytest tests/tool/test_admission_processes.py::test_limit_two_with_four_runs_never_overlaps_more_than_two`

Proposed by phase sase-1vn.4.1.2 (PROPOSED FOLLOW-UP note #1) of epic sase-1vn.4.1; filed by the sase-1vn.4.1 land agent.

During the sase-1vn.4.1.2 reporting phase (2026-11-27, `sase tool run check` run 7d9af4ce on a tree based on 96e87d5984's parent), this node failed once in the full `just check` test lane under heavy host load (load average ~20). The phase's diff (zombie report CLI/TUI) does not touch tool admission. The node then passed 5/5 isolated reruns and a green whole-module run of tests/tool/test_admission_processes.py. Observed fail rate: 1 of 7 runs, only under the loaded parallel lane; it did not reproduce serially.

The root cause is unknown. It could be a missing semantic wait in the overlap measurement, or a real admission-limit violation (more than two concurrent runs at limit two) that only shows under contention. The second would be a product bug in the property this test guards. Related but not a duplicate: sase-1ve tracks a different node in the same module (test_nested_agent_check_keeps_parent_and_never_queues) that also fails only under load.

## Notes

[2026-11-28T13:22:12Z · sase-1vy.land] Fixed by epic sase-1vy phase .5, commit 4c9ccea4b2. This was a test race, not a product admission-limit violation. admit_before_spawn commits the durable admission record before spawn_child (src/sase/tool/executor_run.py run_recorded_body), so on a loaded host two admitted records can precede two child start stamps. The original run 7d9af4ce failed at 'assert 1 == 2' on the start-stamp count, before _max_overlap was ever evaluated, so the overlap property never failed. The test now waits for >=2 holder stamps via the existing _wait_for, then asserts exactly 2 with stamp diagnostics. There are no sleeps, timeout changes, or retries, and all real-process overlap assertions are kept. Focused node passed 5/5 serially, whole module 8/8 serially, 8/8 in the SASE_PYTEST_WORKERS=2 lane, and check 57289fda was green.

## Lineage

```mermaid
flowchart TD
    n0["sase-1vw: test_limit_two_with_four_runs_never_overlaps_more_than_two fails once under a loaded check lane, passes isolated [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1vy.land][1] | Verify close status after landing closes | 2 |
| read-by | [agent:toobig-b9.test_axe_chop_escalation.0--1][2] | Same admission test module; confirm it is a different node before filing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vy.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.toobig-b9.test_axe_chop_escalation.0.md

<!-- sase:referenced-by:end -->
