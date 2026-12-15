# Bead: sase-1wj — Session-name agent show can select a synchronously refused monitor over its successful starter

[Bead Pages](../README.md) / sase-1wj

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1wi.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wi.land.md) · **Size:** large
**Created:** 2026-12-04 08:13:17 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1wi.3][1] | Landing audit found the CLI parity case that phase .3 explicitly permits deferring when the agent-scan wire lacks stop timestamps |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wi/sase-1wi.3.md

<!-- sase:links:end -->

## Description

Discovered while auditing sase-1wi.3, whose plan permits a separate follow-up if CLI parity needs agent-scan wire changes. handle_agents_show calls find_named_agent; the Rust-owned agent_scan/index/named_selection.rs selector ranks settled workflow matches by start timestamp, so a refused alpha--mon wins over alpha--code even though the code turn finishes later. NamedAgentObservationWire has only artifact_dir/process_alive/done_outcome; AgentArtifactLookupHitWire has parent_timestamp but no stop time or monitor identity, so the TUI helper cannot be reused here without widening the shared contract. Reproduced through the installed select_named_agent binding: two done hits matching workflow alpha, code start 20261204090000 outcome completed and monitor start 20261204090100 parent code timestamp outcome failed, select alpha--mon/failed. Scope: supply authoritative role and stop-time observations to Rust, make session/workflow representative selection honor synchronously refused monitors, preserve explicit monitor lookup and real post-starter failures, add Rust/binding/CLI regression tests, and update the sase core revision pin if needed. No Python reimplementation of shared selection. Predates this epic; current core selector was introduced by d2010865 for closed sase-1t3.6.1. Searches across task statuses and the recent-task sweep found no duplicate; active epics have no credible causal ownership.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/agent_scan/index/named_selection.rs; sase src/sase/agents/cli_show.py and src/sase/agent/names/_lookup_named.py`

Call select_named_agent with names=[alpha], two settled ace-run workflow_name=alpha hits alpha--code and later-started alpha--mon, the monitor parent_timestamp pointing at code, and completed/failed observations. It selects alpha--mon/failed regardless of the monitor having stopped before code, because the wire has no stop-time observations. The approved plan plan:202612/tool_run_store_wal_bound.md records the live 1js occurrence.

sase agent show of a completed session can report DONE (failed) and show monitor artifacts although its starter succeeded.

## Lineage

```mermaid
flowchart TD
    n0["sase-1wj: Session-name agent show can select a synchronously refused monitor over its successful starter [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Evaluating bug task beads for ranked fix list | 2 |
| read-by | [agent:research.6j.mus][2] | Review task beads for real bugs for epic ranking | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.mus/README.md

<!-- sase:referenced-by:end -->
