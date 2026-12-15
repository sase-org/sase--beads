# Bead: sase-1pw — Pytest worker-token waiters starve: later scoped runs take freed tokens and a 4-token waiter times out after 45m

[Bead Pages](../README.md) / sase-1pw

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1pt.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pt.land.md) · **Size:** medium
**Created:** 2026-10-30 03:13:11 EDT · **Closed:** 2026-11-17 11:04:43 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1pv][1] | Long foreground checks that cannot be handed off make a starved token wait block the agent turn |
| related | [bead:sase-q2][2] | Earlier suite-gate fix bounded wedged holders; this task is waiter fairness in the same lease code |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1pv/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-q2/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `tests/_suite_gate_lease.py WorkerTokenLease.acquire/_attempt`

`tests/_suite_gate_lease.py` `WorkerTokenLease.acquire` polls `_attempt` every
poll interval with no ticket or arrival order, and each successful attempt
"greedily grows through ceiling". A run that has been waiting cannot reserve
the next freed tokens, so later scoped runs that happen to poll first take them.

Evidence: `just check` ToolRun `43ddd1bdeb9d756471872ee0a7e2bbe5` (sase-1pt.2--1,
2026-10-29, `sase tool show` → `WORKERS pytest lease 0 of 4–4 · budget 4 ·
waited 45m · from scoped`, exit 4). Its stdout
(`~/.sase/tools/logs/43ddd1bdeb9d756471872ee0a7e2bbe5/stdout.log`) prints 89
"Waiting for a SASE pytest worker-token grant of 4 worker tokens" lines. The
holder set rotates while it waits: first pids 2157973 (5) + 2292927 (4), then
2292927 (4) + 2456902 (6), then 2456902 (6) + 3091634 (4, age 74 s when first
seen). pids 2456902 and 3091634 both arrived after this run started waiting and
were granted ahead of it. The run then fails with "Timed out waiting for a SASE
pytest worker-token grant of 4 worker tokens after 2700s".

Repro sketch: hold the pool at capacity with one lease; start waiter A
(floor 4); release and immediately start waiter B before A's next poll; B gets
the grant. A unit test with a fake clock/poll interval can show A starving.


Under sustained concurrent agent checks on athena, a scoped `just check` can
burn its whole 45-minute wait and exit 4 without running a single test, while
newer runs keep getting tokens. The same contention left sase-1pu.3's check
UNDETERMINED (its note #1). Agents lose a full verification cycle and must
rerun. Proposed by sase-1pt.2 (epic sase-1pt, note #1).

## Notes

[2026-11-17T16:04:43Z · 1dg] Backlog triage: fixed by 0c677302d9 (2026-11-04, sase-1ra.4) "feat(tests): add fair FIFO worker-token leases" — cross-process FIFO tickets hold freed tokens for older waiters.

## Lineage

```mermaid
flowchart TD
    n0["sase-1pw: Pytest worker-token waiters starve: later scoped runs take freed tokens and a 4-token waiter times out after 45m [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.grk][1] | Need leftover high-priority seeds named by epic 5 and the unapproved epic 6 draft | 1 |
| read-by | [agent:research.3a.cdx][2] | Final status and ownership check for the ranked cdx recommendations | 2 |
| read-by | [agent:research.3a.cld][3] | Assess validity and impact of candidate task bead for top-10 ranking | 1 |
| read-by | [agent:research.3a.mus][4] | top-10 prioritization research | 1 |
| read-by | [agent:research.4a.cdx][5] | Evaluate high-impact security, data preservation, capacity, and interaction candidates for independent top-seven report | 1 |
| read-by | [agent:sase-1qt.land--4][6] | Refresh epic 6 ranking against current open tasks | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.mus/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md

<!-- sase:referenced-by:end -->
