# Bead: sase-19b — test\_ppid\_walk\_teardown\_of\_starter\_descendants\_leaves\_monitor\_running never sees done.json within 10s under the full parallel lane, passes in isolation

[Bead Pages](../README.md) / sase-19b

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0rv.w0--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0rv.w0.md) · **Size:** large
**Created:** 2026-09-25 11:39:08 EDT · **Closed:** 2026-11-17 11:03:03 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1lp][1] | Same test file and 'monitor never finishes' symptom family under the parallel lane |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1lp/README.md

<!-- sase:links:end -->

## Description

Flake report: the ppid-walk teardown test in tests/monitor/test_monitor_start_supervisor.py fails intermittently under the full lane and passes alone. See the evidence field for the two candidate causes (SIGTERM-vs-detach race, or a 10s wait too tight under load).

CORRECTION to the evidence field: its fail-rate sentence ("1 of 1 observed full-lane runs ... earlier runs of the same tree family in this session did not fail it") is unsupported. This is the only full-lane run of this node that was examined; it failed once and then passed alone. The fail rate is unknown.

---

\## Flake report

- **Test:** `tests/monitor/test_monitor_start_supervisor.py::test_ppid_walk_teardown_of_starter_descendants_leaves_monitor_running`
- **Repro:** `just check-full (or a loaded just test-scoped), then isolated: .venv/bin/python -m pytest -n0 tests/monitor/test_monitor_start_supervisor.py::test_ppid_walk_teardown_of_starter_descendants_leaves_monitor_running -q`

On 2026-09-25 (master f648e88e4 plus an unrelated ACE header-card diff that touches no monitor code), `just check` (monitor y9gc9v3aezt8, sase tool run 945f3a716809a1eed2a035d9e2c5af93) escalated test-scoped to the full lane (11 xdist workers, 47406 items, 23m05s wall). This node was one of two failures out of 47,394 (the other, test_bootstrap_issue_enroll_hello_round_trip_through_real_gateway, is already tracked as sase-13h):

    tests/monitor/_fixtures.py:177: AssertionError
    monitor at .../popen-gw6/test_ppid_walk_teardown_of_sta0/.sase/projects/proj/artifacts/ace-run/202609/25/20260925110654 never finished

The failing line is `done = wait_for_done(record.artifacts_dir, timeout=10.0)` in tests/monitor/test_monitor_start_supervisor.py: no `done.json` appeared within 10 s of the test SIGTERMing every descendant of the pytest worker.

Serial reproduction: none. Re-run alone on the same unchanged tree (`pytest -n0`, project defaults) it passed in 13.16s (this node: 5.56s setup, 3.79s call). Fail rate: 1 of 1 observed full-lane runs of this tree; earlier runs of the same tree family in this session did not fail it, so it is intermittent under load.

Two candidate causes, neither confirmed:

1. Race. `_signal_descendants(os.getpid(), SIGTERM)` runs immediately after `start_monitor` returns and signals every process still in the worker's ppid tree. If the supervisor has not yet detached (setsid / reparent) or installed its SIGTERM handling when the signal lands, it dies and never writes `done.json`. Host contention widens that window. The assertion message would look identical to a slow run.
2. Budget. The wait is 10 s while the fixture default POLL_TIMEOUT is 60 s, and the call alone takes 3.79 s on an idle host, so a saturated host can exceed 10 s legitimately.

To tell them apart, capture the supervisor's exit status and supervisor log when `done.json` is missing (today the assertion reports only the artifacts dir), and re-run the node in a loop under `stress`-style CPU load with the wait raised to 60 s: a pass means budget, a persistent failure means the SIGTERM race.

## Notes

[2026-11-17T16:03:03Z · 1dg] Backlog triage: fixed by 4a7ce0f330 (2026-11-07) — this node's wait_for_done(timeout=10.0) now uses the 60s POLL_TIMEOUT; 539afb211e documents the early-SIGTERM-before-import mechanism.

## +1 Evidence

> **+1** by `sase-19x.land` · 2026-09-26 14:30:23 EDT
> **Observed since:** 2026-09-26 14:14:08 EDT
>
> Proposed by sase-19x.5 note #4: test_ppid_walk_teardown_of_starter_descendants_leaves_monitor_running failed in loaded full-suite run and passed focused on unchanged tree; same node.

## References

- file:monitor-stage:test-scoped-667468-1790349735576914743-8949acab

## Lineage

```mermaid
flowchart TD
    n0["sase-19b: test_ppid_walk_teardown_of_starter_descendants_leaves_monitor_running never sees done.json within 10s under the full parallel lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0rv.w0--2][1] | verify the flake bead I just created renders as intended | 4 |
| read-by | [agent:159--1][2] | Inspect a candidate existing owner for repeated monitor supervisor environment test failures | 1 |
| read-by | [agent:sase-1ph.land][3] | Candidate owner for sase-1ph.3 scoped-check failures | 1 |
| read-by | [agent:sase-1pj.2.1.3][4] | Check existing tracker for a reproduced baseline monitor failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0rv.w0.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.159.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ph.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pj.2.1.3/README.md

<!-- sase:referenced-by:end -->
