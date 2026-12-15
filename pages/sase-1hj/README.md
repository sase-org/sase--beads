# Bead: sase-1hj — Lengthen the 60 s runner wait fallback once release telemetry shows \>=90% non-fallback releases

[Bead Pages](../README.md) / sase-1hj

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1hf.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md) · **Size:** small
**Created:** 2026-10-07 21:38:35 EDT · **Closed:** 2026-11-27 10:09:47 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1hf][1] | Proposed by the sase-1hf wait-lane repair epic (sase-1hf.5 PROPOSED FOLLOW-UP note #1); see its plan and telemetry keys |
| related | [bead:sase-1hn][2] | Both are gated on the same post-deploy wait_release_source / wait_release_latency_s telemetry |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hf/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hn/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

After `sase update` deploys epic sase-1hf (wait lane repair), evaluate the new wait release telemetry and, if it qualifies, lengthen the parked runner's direct-resolution fallback.

1. Tally `wait_release_source` over a representative window (at least a day of runs) with the recipe in `docs/axe.md` ("Wait release telemetry"). Count only dependency releases: `ready_json` + `manual` versus `runner_fallback` (exclude `startup` and `timer`).
2. If at least 90% of dependency releases are non-fallback, raise `_WAIT_DEPENDENCY_FALLBACK_INTERVAL` in `src/sase/axe/run_agent_wait.py` from 60 s to 180-300 s. Update `tests/test_run_agent_wait_fallback.py` and the fallback wording in `docs/axe.md`.
3. If the share is below 90%, record the measured split and `wait_release_latency_s` p50/p95 on this bead and stop. The ready-json lane is still underperforming, so lengthening the fallback would slow releases.

Benefit: each fallback pass builds a full project dependency index (~5 s) per live waiter per minute. A longer interval removes most of that cost once `wait_checks` is the primary release path.

Proposed by phase bead sase-1hf.5 (lane-split) in PROPOSED FOLLOW-UP note #1, item 1. Filed by the sase-1hf land agent.


The sase-1hf plan explicitly deferred this change. The report gates it on Phase 0 telemetry ("once >=90% of releases come via ready.json"), and that data cannot exist until the epic is deployed and has run for a while.

## Notes

[2026-11-27T15:09:47Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: The lean waiter (e87247599b, 2026-11-22) replaced this mechanism. run_agent_wait.py hands blocked runners to run_agent_lean_wait.py after LEAN_WAIT_HANDOFF_AFTER_SECONDS=30, before the 60 s fallback can fire. The waiter probes every 1800 s while the wait_checks heartbeat is fresh (DEFAULT_HEALTHY_PROBE_INTERVAL_SECONDS) and every 60 s only when it is stale, so the premise of a full-index fallback per waiter per minute is gone.

## Lineage

```mermaid
flowchart TD
    n0["sase-1hj: Lengthen the 60 s runner wait fallback once release telemetry shows &gt;=90% non-fallback releases [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1hf.land][1] | Verify which related links were recorded after a timed-out link batch | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md

<!-- sase:referenced-by:end -->
