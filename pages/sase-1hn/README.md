# Bead: sase-1hn — Scoped or incremental wait resolution (then scheduler event-wake) if release latency misses p50 \<=5 s / p95 \<=15 s

[Bead Pages](../README.md) / sase-1hn

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1hf.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md) · **Size:** large
**Created:** 2026-10-07 21:39:05 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1hf][1] | Proposed by the sase-1hf wait-lane repair epic (sase-1hf.5 PROPOSED FOLLOW-UP note #1); see its plan and telemetry keys |
| related | [bead:sase-1hj][2] | Both are gated on the same post-deploy wait_release_source / wait_release_latency_s telemetry |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hf/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hj/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

After sase-1hf, a `wait_checks` run with at least one live waiter is still O(history). On athena (sase-1hf.4 note #2) it took walk 0.53 s + filesystem view build 3.16 s + `add_many` 4.97 s ≈ 8.7 s per live tick. Expected named-agent release latency is therefore ~7-12 s (pulse → ≤2 s tick → ~6-9 s run → ≤0.5 s runner poll). The research exit criterion is p50 ≤ 5 s / p95 ≤ 15 s.

Once deployed telemetry (`wait_release_latency_s` in agent_meta.json; see the "Wait release telemetry" section of `docs/axe.md`) confirms the miss:
1. Make wait resolution scoped or incremental. Build the dependency view only for projects and names that live waiters reference, or maintain it incrementally from the completion pulse, instead of reading every agent_meta.json on each live tick. Keep the fresh-membership confirmation and the fail-closed release invariant.
2. If latency still misses, implement Phase 2 of research report `research:202610/wait_wakeup_jobs_vs_service_procs` (scheduler event-wake on the pulse instead of the 2 s routine tick).

Proposed by phase bead sase-1hf.5 (lane-split) in PROPOSED FOLLOW-UP note #1, item 5. Filed by the sase-1hf land agent.


sase-1hf implemented research Phases 0 and 1 only. Phases 2 and 3 and scoped resolution were explicitly out of scope and gated on post-deploy latency data.

## Notes

[2026-10-11T23:19:39Z · sase-1jy.land] Item 1 (scoped wait resolution) is implemented by epic sase-1jy (plan:202610/wait_checks_scoped_view.md; commits b59b8a78bd, 9982db1942, fe77e92d56, 814dbcafb4, 89572caad6, d289b664a6). wait_checks builds a scoped view (rows whose identity keys intersect live named/bead waiters' keys plus each waiter's own dir), selected through a persistent stat-fingerprinted scope-key cache (~/.sase/cache/wait_scope_keys.json); only @tribe, hood, fork-source, identity, and armed-epic-follow shapes keep the full view, built lazily at most once per tick. Parked runners' startup and 60 s fallback use the same scoped project view. Fresh-membership confirmation and the fail-closed release invariant are unchanged. Final read-only timings (athena 2026-10-11, load ~9-14): live tick with 24 live waiters 4,620 ms full vs 1,177 ms scoped with a warm cache (17,935 vs 112 view rows); runner fallback 3,229 ms full vs 522 ms scoped warm; warm-cache host parity sweep 0 mismatches over 900 scopable markers. Item 2 (scheduler event-wake) remains gated on post-deploy wait_release_latency_s telemetry; this task stays open for it.

## Lineage

```mermaid
flowchart TD
    n0["sase-1hn: Scoped or incremental wait resolution (then scheduler event-wake) if release latency misses p50 &lt;=5 s / p95 &lt;=15 s [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:a4][1] | Check whether parked-runner fallback rebuild of the bead read model observed on athena is already tracked/fixed | 1 |
| read-by | [agent:sase-1hf.land][2] | Verify which related links were recorded after a timed-out link batch | 1 |
| read-by | [agent:sase-1jy.land][3] | Landing note target: confirm sase-1hn item 1/item 2 scope before recording the sase-1jy implementation | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.a4.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md

<!-- sase:referenced-by:end -->
