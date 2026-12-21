# Bead: sase-21w — Readopted held monitor never supersedes its failed turn, so session waiters stay WAITING forever

[Bead Pages](../README.md) / sase-21w

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pg](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1pg/README.md) · **Size:** large
**Created:** 2026-12-21 07:33:37 EST

## Description

Observed live on athena 2026-12-20/21 while diagnosing why epic sase-21s's swarm stalled.

\## What happened

1. Phase turn `sase-21s.3--1` (artifacts `ace-run/202612/20/20261220171046`) landed
   5f802599ca, closed bead sase-21s.3 as done (18:29 EST) and staged CI monitor
   `qvdaxehx0rj2`.
2. Host adoption of that staged monitor crashed with `ImportError: cannot import name
   'discard_staged_handoff_locked' from 'sase.agent.staged_handoff'` (code-swap skew:
   `failure_facts.skew_suspect=true`; the symbol arrived in cbe2a4343f mid-run). done.json
   records `outcome=failed`, `recovery.state=declined` ("holding a question, plan, or
   gate marker").
3. The owner-approved `sase agent readopt sase-21s.3--1 -j` launched the held monitor
   as `sase-21s.3--mon-0` (`ace-run/202612/20/20261220183134`). It finished
   `outcome=monitored`, `monitor_state=completed`, exit 0, Master Gate 50695300993
   green.
4. But mon-0's done.json has **no** `monitor_followup_agent` / `monitor_followup_outcome`
   keys (compare `sase-21s.3--mon` and `sase-21s.2--mon`, which record
   `monitor_followup_outcome=launched`).
5. `_is_superseded_failed_handoff_turn_member()` in
   `src/sase/core/wait_dependency_resolution/_index_entities.py` only drops a failed
   agent turn when a monitor/gate parented to it has a followup outcome in
   `SUCCESSFUL_TURN_FOLLOWUP_OUTCOMES` and its follow-up agent is in the generation. So
   `sase-21s.3--1` remains the newest failed member and the session settles FAILED
   forever.

\## Repro / evidence

    sase agent wait sase-21s.3 -j -t 60   # settled=failed, member sase-21s.3--1 outcome=failed
    sase agent list -a -j                 # sase-21s.4 / .7 / .land WAITING, waiting_for includes sase-21s.3

Bead sase-21s.3 notes #9 and #11 (tailnet-3a.5.3) record the same diagnosis.

\## Impact

Every `%w(<session>)` waiter on such a session stays WAITING indefinitely even though
the bead closed done and CI is green. For sase-21s this froze 6 agents (.4, .5, .6,
.7, .8, .land) for 13h+ with no STRANDED surfacing; `readopt`, the documented recovery,
does not release them.

\## Fix direction (for the worker to decide)

Either have readopt (or monitor settlement for a readopted held handoff) record a
successful supersession that the resolver honours, or let the resolver treat a
successfully completed readopted monitor parented to a `handoff_not_adopted` failed
turn as superseding it. Consider whether readopt should rewrite the starter's verdict.
Mind the Rust boundary (sase-1v3 ports session rollup to sase-core).

---

\## Bug

- **Location:** `src/sase/core/wait_dependency_resolution/_index_entities.py:_is_superseded_failed_handoff_turn_member + sase agent readopt monitor settlement (no monitor_followup_* on readopted monitor)`

sase agent wait sase-21s.3 -j -t 60 settles failed (member sase-21s.3--1 outcome=failed) although readopted monitor sase-21s.3--mon-0 completed green; sase-21s.4/.7/.land stay WAITING

Session %w waiters never release after a readopt; sase-21s froze 6 agents for 13h+ without STRANDED surfacing

## Lineage

```mermaid
flowchart TD
    n0["sase-21w: Readopted held monitor never supersedes its failed turn, so session waiters stay WAITING forever [open]"]
```
