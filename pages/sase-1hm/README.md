# Bead: sase-1hm — Archive waiting.json for runners dead longer than N hours after deciding TUI, retention, and lifecycle effects

[Bead Pages](../README.md) / sase-1hm

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1hf.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md) · **Size:** large
**Created:** 2026-10-07 21:38:58 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1hd][1] | sase-1hd's third fix item (archive dead waiting.json) was deferred by sase-1hf to this task |
| related | [bead:sase-1hf][2] | Proposed by the sase-1hf wait-lane repair epic (sase-1hf.5 PROPOSED FOLLOW-UP note #1); see its plan and telemetry keys |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hd/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hf/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Add a housekeeping sweep that archives (renames or moves) `waiting.json` for runners that have been provably dead for longer than N hours. At sase-1hf.4 measurement time, 795 of 904 markers on athena belonged to dead runners. Most are older than 7 days.

First decide the effect on every consumer that treats `waiting.json` as a live marker:
- TUI `WAITING` status (`src/sase/ace/tui/models/_loaders/_meta_enrichment_filesystem.py`)
- continuation retention (`src/sase/core/continuation_retention.py`)
- project lifecycle live markers (`src/sase/main/project_handler_lifecycle.py`)
- the runner-slot queue and the artifact index waiting projection

Reuse `sase.axe.wait_marker_scan.scan_waiting_markers` plus `waiting_runner_liveness` (dead = `stopped_at` or a recorded pid that `is_process_alive` reports gone). Never archive `unknown` liveness.

Proposed by phase bead sase-1hf.5 (lane-split) in PROPOSED FOLLOW-UP note #1, item 4. Also the deferred third item of task sase-1hd. Filed by the sase-1hf land agent.


sase-1hf deliberately deferred this. Its live-waiter filter already makes dead markers cost `wait_checks` ~0.04 s, so the sweep is hygiene, not latency. Removing or renaming the marker also changes TUI, retention, and lifecycle behaviour, which needs its own decision.

## Lineage

```mermaid
flowchart TD
    n0["sase-1hm: Archive waiting.json for runners dead longer than N hours after deciding TUI, retention, and lifecycle effects [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1hf.land][1] | Verify which related links were recorded after a timed-out link batch | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md

<!-- sase:referenced-by:end -->
