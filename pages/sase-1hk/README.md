# Bead: sase-1hk — Full-history query\_agent\_artifact\_index (~11-12 s at 15.7k rows) keeps bead\_claim\_checks at ~33 s per run

[Bead Pages](../README.md) / sase-1hk

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1hf.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md) · **Size:** large
**Created:** 2026-10-07 21:38:42 EDT · **Closed:** 2026-11-27 10:08:41 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1hd][1] | sase-1hd asked whether bead_claim_checks' 33 s runtime has the same full-history cause; this task owns that question |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hd/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `sase-core query_agent_artifact_index; src/sase/scripts/_chop_bead_claim_scan.py (query_ace_run_index_records)`

Measured read-only on athena on 2026-10-07 while planning sase-1hf (16.8k ace-run artifacts across 37 projects):

- The Rust `query_agent_artifact_index` full-history query takes ~11-12 s for 15.7k ace-run rows with any option set. `agent_scan_wire_from_dict` decode adds ~2.5 s, `asdict` rows ~2 s, and `WaitDependencyIndex.add_many` ~3 s. An active-tier-only query takes 2.3 s.
- Rust `scan_agent_artifacts` with `include_waiting` takes ~12 s.
- The Python filesystem walk of every project's ace-run dirs takes 0.25 s, and reading every agent_meta.json takes ~2-2.5 s.

`bead_claim_checks` still uses the full-history index query: `query_ace_run_index_records` in `src/sase/scripts/_chop_bead_claim_scan.py`, called through `src/sase/scripts/_chop_incremental_index.py`. That likely explains its ~33 s runs. sase-1hf moved `wait_checks` and `sidecar_auto_sync` off the index route. `bead_claim_checks` remains on it, in the 10 s `waits` routine.

Repro: time `query_ace_run_index_records(sase_projects_dir())` in a read-only Python snippet on a host with ~15k ace-run artifacts. Compare it with `sase.axe.wait_marker_scan.scan_waiting_markers(sase_projects_dir())`.

Fix direction (sase-core per the Rust core boundary): make the full-history index query scale (avoid the full decode/scan per call, or serve a narrow pre-launch/claim projection). Otherwise move `bead_claim_checks` to a filesystem or active-tier route as sase-1hf did for `wait_checks`.

Proposed by phase bead sase-1hf.5 (lane-split) in PROPOSED FOLLOW-UP note #1, item 2. Also the unaddressed "check bead_claim_checks's 33 s runtime" item from task sase-1hd. Filed by the sase-1hf land agent.


`bead_claim_checks` runs of ~33 s overrun the 10 s `waits` routine every tick, delaying bead-claim reconciliation and `epic_launch_flush`. Any other caller of the full-history index query pays ~12 s per call on a long-lived host.

## Notes

[2026-11-27T15:08:41Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: d1c93c6bea (2026-11-21, perf(axe): bound bead_claim_checks and agent_auto_restart index reads) took the bead's fix direction. Ticks now read the active tier plus a 24h completed window via query_claim_window_payloads, with a full-history sweep at most hourly; measured 18.7s -> ~0.95s per tick (hourly sweep 7.1s). Current _chop_bead_claim_scan.py confirms the bounded window.

## Lineage

```mermaid
flowchart TD
    n0["sase-1hk: Full-history query_agent_artifact_index (~11-12 s at 15.7k rows) keeps bead_claim_checks at ~33 s per run [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.mus][1] | top-10 prioritization research | 1 |
| read-by | [agent:research.4a.cdx][2] | Compare data-integrity and systemic throughput alternatives against the priority shortlist | 1 |
| read-by | [agent:sase-1hf.land][3] | Verify which related links were recorded after a timed-out link batch | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.mus/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md

<!-- sase:referenced-by:end -->
