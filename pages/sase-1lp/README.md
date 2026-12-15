# Bead: sase-1lp — test\_start\_monitor\_reparents\_the\_supervisor\_before\_return reports 'monitor never finished' under the loaded scoped check lane, passes in isolation

[Bead Pages](../README.md) / sase-1lp

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1lh.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.land.md) · **Size:** large
**Created:** 2026-10-16 16:31:29 EDT · **Closed:** 2026-11-17 11:03:29 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-19b][1] | Same test file and 'monitor never finishes' symptom family under the parallel lane |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-19b/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/monitor/test_monitor_start_supervisor.py::test_start_monitor_reparents_the_supervisor_before_return`
- **Repro:** `sase tool run check (escalated scoped lane under host load)`

Failed with 'AssertionError: monitor at /var<tmp> never finished' in ToolRun ba2799f197dadd82605f4c5078f1f35b (2026-10-16); ToolRun triage classified it KNOWN via clean-base witness 3f8120f3632f086a9c76b57b2810. Passed serially in isolation on master 97825eee1d (sase-1lh lander). Same file and symptom family as sase-19b (different node). Root cause unproven.

## Notes

[2026-11-17T16:03:29Z · 1dg] Backlog triage: 4a7ce0f330 removed the teardown wait_for_done(timeout=10.0) that raised 'monitor never finished'; 539afb211e documents the cause.

## Lineage

```mermaid
flowchart TD
    n0["sase-1lp: test_start_monitor_reparents_the_supervisor_before_return reports 'monitor never finished' under the loaded scoped check lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:159--1][1] | Inspect a candidate existing owner for repeated monitor supervisor acknowledgment test failures | 1 |
| read-by | [agent:sase-1ph.land][2] | Candidate owner for sase-1ph.3 scoped-check failures | 1 |
| read-by | [agent:sase-1pj.2.1.4][3] | Need whether monitor-start ack failures are already tracked as flakes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.159.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ph.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pj.2.1.4/README.md

<!-- sase:referenced-by:end -->
