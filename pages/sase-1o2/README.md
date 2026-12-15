# Bead: sase-1o2 — test\_run\_supervisor\_chatty\_command\_does\_not\_hit\_idle\_timeout returns 1 in the full lane and passes serially

[Bead Pages](../README.md) / sase-1o2

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.13o--4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.13o.md) · **Size:** large
**Created:** 2026-10-24 12:56:27 EDT · **Closed:** 2026-11-17 11:03:26 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-lk][1] | Same supervisor test module; EOF and teardown fixes may overlap investigation, but the failing chatty-child completion node is distinct. |
| related | [bead:sase-nd][2] | Same monitor timeout test module; this report is a chatty-child failure, while sase-nd concerns a different wall-clock no-hang bound. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-lk/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nd/README.md

<!-- sase:links:end -->

## Description

Investigate the supervisor chatty-child completion failure without weakening the expected successful-completion contract. The fixture emits four flushed ticks 50 ms apart with a 200 ms idle limit. Scheduling pressure is a hypothesis; the exact cause is not established. Existing sase-nd covers a different no-hang bound, and sase-lk covers different EOF/teardown nodes.

---

\## Flake report

- **Test:** `tests/monitor/test_monitor_supervise_timeout.py::test_run_supervisor_chatty_command_does_not_hit_idle_timeout`
- **Repro:** `sase tool run check`

On 2026-10-24, ToolRun 9d45b02b05704de87208231c5e45c311 exited 1: this node returned 1 instead of 0 under 14 workers, with 57337 passed and 17 skipped. On the unchanged staged tree atop 7b1b437558, ToolRun 2ed316493c37896ce6bd24259b34a349 reran exactly this node with SASE_PYTEST_WORKERS=1 and exited 0. Observed rate on this tree: 1/1 failing broad runs, 0/1 failing serial reruns; insufficient evidence for a stable rate. The mandatory check remains a failed check, not a pass.

## Notes

[2026-11-17T16:03:26Z · 1dg] Backlog triage: 4a7ce0f330 rewrote this test with an sh ticker (no interpreter start-up inside the idle window) and a 1.0s idle window over 30 ticks.

## References

- file:explicit:7fc04c8b30c432d4bd1fd53c

## Lineage

```mermaid
flowchart TD
    n0["sase-1o2: test_run_supervisor_chatty_command_does_not_hit_idle_timeout returns 1 in the full lane and passes serially [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1nn.8.4.3.2][1] | Need prior phase routing and owners for gate-test CI failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nn.8.4.3.2/README.md

<!-- sase:referenced-by:end -->
