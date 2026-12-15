# Bead: sase-uz — test\_chops\_run\_concurrently asserts a fixed 1.8-second host-speed ceiling

[Bead Pages](../README.md) / sase-uz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-um.5.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-um.5.1.land.md) · **Size:** small
**Created:** 2026-08-28 03:28:30 EDT

## Previously Closed

> ↺ Closed 2026-09-18T16:14:03Z · canceled
>
> Stale task bead swept from triage.
>
> Reopened 2026-11-18T00:44:46Z by a +1 from @sase-1tb.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-xb][1] | same root cause class: a test asserting a fixed absolute wall-clock ceiling that host contention can exceed |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xb/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY phase bead sase-um.5.1.3 note #3. tests/test_axe_lumberjack_tick.py::test_chops_run_concurrently failed once in Master Gate run 33076444255: two mocked one-second chops completed in 2.0 seconds versus the test fixed elapsed < 1.8 assertion. A direct same-tree rerun passed in 3.77 seconds overall with a 1.01-second call. Current source proves concurrency only by sleeping one second in each mock and imposing that absolute wall-clock ceiling, so host scheduling pressure can fail the test without serial chop execution. Replace the machine-speed assertion with synchronization or overlap evidence that directly proves both chops run concurrently, while preserving the call-count and metrics assertions.

---

\## Flake report

- **Test:** `tests/test_axe_lumberjack_tick.py::test_chops_run_concurrently`
- **Repro:** `just test`

Failed once in Master Gate run 33076444255 at 2.0 seconds against elapsed < 1.8; immediate local rerun passed with a 1.01-second call. One full-lane failure and one isolated pass on the same tree. The current fixed sleep plus elapsed ceiling measures scheduler speed as well as concurrency.

## +1 Evidence

> **+1** by `sase-1tb.land` · 2026-11-17 19:44:46 EST
> **Observed since:** 2026-11-17 19:27:08 EST
>
> Recurred 2026-11-17, PROPOSED BY phase bead sase-1tb.5 note #1 (epic sase-1tb): tests/test_axe_lumberjack_tick.py::test_chops_run_concurrently failed once under host load at 1.99s vs the fixed elapsed < 1.8 ceiling during sase tool run a1ef331615169b4b2e7d3e1cc4293112; an isolated rerun on the same tree passed in 1.08s. The source at origin/master f28da33a13 still asserts 'elapsed < 1.8' (tests/test_axe_lumberjack_tick.py:445), so the root cause described here (wall-clock ceiling measuring scheduler speed rather than overlap) is unchanged.

## Lineage

```mermaid
flowchart TD
    n0["sase-uz: test_chops_run_concurrently asserts a fixed 1.8-second host-speed ceiling [ready]"]
```
