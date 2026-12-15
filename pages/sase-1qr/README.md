# Bead: sase-1qr — Rust agent scans drop process\_identity, so the PID-reuse guard degrades to PID-only for scanned records

[Bead Pages](../README.md) / sase-1qr

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1om.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1om.land.md) · **Size:** medium
**Created:** 2026-11-01 15:19:54 EST · **Closed:** 2026-11-12 19:17:15 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1om][1] | Proposed by sase-1om.1; roster-fixes kept monitor PID-reuse exclusion through supervisor_identity only |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1om/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-1om.1 (PROPOSED FOLLOW-UP note #1) of epic sase-1om. Landing agent
sase-1om.land confirmed it at sase-core 16a3ed0: nothing under
`crates/sase_core/src/agent_scan/` mentions `process_identity`.

\## Defect

The Python scan-wire mirrors declare `process_identity` on agent_meta and on the running
marker (src/sase/core/agent_scan_wire_markers.py), and the liveness probes read it:
`record_liveness_probe` in src/sase/core/runner_slots/_scan.py and the listing probe in
src/sase/agent/_running_listing_common.py. The Rust agent scan (`scanner.rs` / `wire.rs`)
never projects the generic `process_identity`, so a real scan of metadata containing,
for example, `boot:99` returns None. Only the monitor-specific `supervisor_identity` is
projected; roster-fixes (sase-1om.1) uses it to keep reused-PID exclusion for monitors.

\## Impact

For every non-monitor record that comes from a Rust scan, including admission's
`runner_slots.scan.json` cache, `sase agent list`, and the machine capacity report, the
PID-reuse guard silently degrades to a PID-only check. A dead agent whose PID was reused
can look live and hold phantom runner capacity.

\## Fix sketch

Project `process_identity` from agent_meta.json and the RUNNING marker in the sase-core
agent scan wire and scanner, update the binding round-trip tests, and decide whether
existing artifact-index payloads need a refresh or a schema bump so indexed records gain
the field. Move sase's `sase-core-revision.txt` pin past the core commit (see
docs/rust_backend.md), and add a sase-side test that a scanned record carries the
identity through to the liveness probe.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/agent_scan/{scanner.rs,wire.rs} (no process_identity projection); consumers src/sase/core/runner_slots/_scan.py:record_liveness_probe and src/sase/agent/_running_listing_common.py`

Write an ace-run artifact whose agent_meta.json (or RUNNING marker) carries process_identity boot:99, scan it through the Rust agent scan binding, and observe record.agent_meta.process_identity is None.

Non-monitor records from Rust scans (admission scan cache, sase agent list, machine capacity report) lose PID-reuse protection; a dead agent with a recycled PID can look live and hold phantom runner capacity.

## Notes

[2026-11-13T00:17:15Z · sase-1sd.land] Fixed by epic sase-1sd phase .6 (qr_ride_along=include): sase-core 3416e4e2 projects process_identity from agent_meta and the RUNNING marker through the scanner and wire, and bumps the artifact-index schema so cached rows rescan. Sase c77ff7e8f7 bumps AGENT_ARTIFACT_INDEX_SCHEMA_VERSION to 37, falls back to running.process_identity in _lookup_named, moves the pin to 3416e4e2, and adds a slot-capacity liveness test that carries the identity to the probe.

## Lineage

```mermaid
flowchart TD
    n0["sase-1qr: Rust agent scans drop process_identity, so the PID-reuse guard degrades to PID-only for scanned records [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.cdx][1] | Independently assess high-impact task candidates and current evidence | 1 |
| read-by | [agent:research.4a.cdx][2] | Final eligibility check for seven independently recommended existing task beads | 2 |
| read-by | [agent:research.4a.final][3] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:research.4a.grk][4] | Need hijack/publication/TUI epic status and remaining small-CI candidate details | 1 |
| read-by | [agent:research.4a.mus][5] | research next-7 ranking: candidate detail | 1 |
| read-by | [agent:sase-1qt.land--4][6] | Refresh current backlog and epic ownership review | 2 |
| read-by | [agent:sase-1sd.6][7] | Need the assigned process-identity bug evidence and every note for the approved ride-along | 1 |
| read-by | [agent:sase-1sd.land][8] | Need task bead status for epic landing | 1 |
| read-by | [agent:sase-1t3.10.1.land][9] | Check whether the prior process-identity scan defect duplicates the proposed compact supervisor follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.6/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1t3.10.1.land.md

<!-- sase:referenced-by:end -->
