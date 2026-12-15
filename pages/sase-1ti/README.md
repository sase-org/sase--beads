# Bead: sase-1ti — Rust artifact scans omit hold ownership and status-bucket overrides

[Bead Pages](../README.md) / sase-1ti

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1t3.10.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1t3.10.1.land.md) · **Size:** medium
**Created:** 2026-11-18 11:20:53 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1t3.10.1][1] | Proposed by phase .1 note #2; independent older full-scanner omissions share compact projection files with the landing repair, so workers should reuse newer changes. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1t3/sase-1t3.10.1.md

<!-- sase:links:end -->

## Description

Proposed by sase-1t3.10.1.1 PROPOSED FOLLOW-UP note #2. At sase fbc1e34fbc with core list contract 8cedd45d contained in pin 71c59dca, a real scan_agent_artifact_dirs binding call over agent_meta.json containing status_bucket=needs_input and waiting.json containing held_by=holder, hold_expires_at=2000000000 returns none of those keys. Python AgentMetaWire/WaitingMarkerWire and enrich_agent_from_meta_wire already support them, and the filesystem waiting overlay displays them. The Rust full AgentMetaWire/WaitingMarkerWire and scanner omit them; git show 8cedd45d^:crates/sase_core/src/agent_scan/wire.rs also lacks all three fields, so this is not caused by the compact projection. Add the scalar fields and parsing in sase-core, carry them through the compact list projection as list facts, test source/index/PyO3 and frontend parity, consider cached index refresh, and ship the containing core pin through host finalization. Do not defer these list/grouping facts to selected detail. Searches across all task statuses/types and the last-week task sweep found no semantic duplicate; sase-1qr fixed generic process identity and is distinct. Active capacity epic sase-1sl.1 only optimizes capacity candidate selection, not these missing display fields; no credible active causal owner found.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/agent_scan/{wire.rs,scanner.rs,list/project.rs,list/wire.rs}; Python _meta_enrichment_wire.py`

Create an ace-run directory with agent_meta.json {"name":"fixture","status_bucket":"needs_input"} and waiting.json {"waiting_for":["gate"],"held_by":"holder","hold_expires_at":2000000000}; call sase_core_rs.scan_agent_artifact_dirs(projects_root,[artifact_dir]); inspect records[0].agent_meta and .waiting: all three fields are missing.

Indexed/source-scan agent rows lose hold chips and authored grouping/status-bucket overrides even though the filesystem frontend understands them.

## References

- file:explicit:390183b0f5d7c729aaa2f505
- file:explicit:b20e7bc07e4622a2fb08abb5

## Lineage

```mermaid
flowchart TD
    n0["sase-1ti: Rust artifact scans omit hold ownership and status-bucket overrides [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ux.land][1] | Check if session rollup port to sase-core duplicates this task | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ux.land.md

<!-- sase:referenced-by:end -->
