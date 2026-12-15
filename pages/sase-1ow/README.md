# Bead: sase-1ow — Zero-weight (-w 0) wait monitors bucket as Running and inflate the Agents tab running count

[Bead Pages](../README.md) / sase-1ow

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.14r](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.14r.md) · **Size:** large
**Created:** 2026-10-27 10:36:18 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1wb][1] | Adjacent zero-weight classification defect: sase-1ow covers Agents-tab status bucketing of -w 0 wait monitors; sase-1wb covers the capacity view mislabeling explicit-zero LLM workers as wait monitors |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wb/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/monitor/models.py:MonitorRecord.status_bucket; src/sase/monitor_state.py:monitor_state_bucket`

Observed 2026-10-27 on athena (TUI screenshot ~/tmp/screenshots/20261027_102338.png): the Agents tab header read "7 running" and the Running group held `sase (WAITING CORE)` (sase-1oe.4) and `sase (WAITING CUTOVER)` (sase-1n6.10), while the capacity meter read "athena cap 5/8".

Both rows are monitor members started with `-w 0`: their agent_meta.json records `queue_weight: 0.0` and `monitor_queue_weight_overridden: true`. One polls `tools/ratchet_core_pin --check` and the other polls `sase bead read` every 5 minutes. Neither holds runner capacity.

Repro: start any pure wait with `sase monitor start -w 0 -s 'SLEEPING FOR 600s' -S 'SLEPT FOR 600s' -- sleep 600` inside an agent, then
- `sase monitor list --json` reports `"status_bucket": "Running"` for it, and
- the Agents tab files the agent (or its clan) under Running and counts it in the header's running total.

Cause: `MonitorRecord.status_bucket` (src/sase/monitor/models.py) returns "Running" for every non-terminal monitor, and `monitor_state_bucket` (src/sase/monitor_state.py, written into member meta by monitor/supervise.py, reconcile.py, proc_adapter.py) maps state "running" to "Running". Neither consults the monitor's zero queue weight, which is recorded only in the member's agent meta, not on the monitor record.


The running count and Running group overstate live work by every pure wait: CI watches, release watches, sleeps, and bead/core pollers (100+ such monitors in the last two weeks). The header disagrees with the capacity meter, and "WAITING ..." labels appear under the Running heading, which reads as a bug to the user. Fixing it is not a one-liner. Moving these rows to Waiting changes clan label mirroring: `clan_status_source_index` in src/sase/agent/status_buckets.py mirrors only a lone Running/Starting member, so a clan would degrade from "WAITING CORE" to a bare "WAITING". It also needs an audit of every consumer of the in-flight buckets (IN_FLIGHT_STATUS_BUCKETS, agent_row_is_in_flight, the Waiting-group time column, `sase agent list`, the mobile summary) and a check of the Rust-core boundary for shared bucket semantics.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ow: Zero-weight (-w 0) wait monitors bucket as Running and inflate the Agents tab running count [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.79.final][1] | Check whether the _holding_kind explicit-zero misclassification duplicates this zero-weight bucketing bug | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.79.final/README.md

<!-- sase:referenced-by:end -->
