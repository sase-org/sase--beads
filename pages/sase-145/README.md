# Bead: sase-145 — Persist ToolRun finish diagnostics in sase-core so a settled run can explain its own failure

[Bead Pages](../README.md) / sase-145

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-135.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-135.land/README.md) · **Size:** medium
**Created:** 2026-09-20 12:15:52 EDT · **Closed:** 2026-09-24 16:10:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-141][1] | Both sit on the sase tool run spawn-failure path (127/126): sase-141 makes the recorded run id reachable there, sase-145 makes the typed failure reason durable. Fixing them together avoids two passes over the same executor branch. |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-141/README.md

<!-- sase:links:end -->

## Description

`sase tool run` computes several typed diagnostics that never become durable, because `canonical_event` in sase-core strips the `diagnostics` field and `tool_run_finish` stores none of its own:

- the typed spawn-failure reason (executable not found vs. present but not executable) behind exit 127 / 126,
- stage-ingest diagnostics from reading a torn or malformed `events.jsonl`,
- log-write facts (which retained log could not be written, and why).

All three are printed to the operator at the time of the run and then lost. `sase tool show RUN` and `sase tool show RUN -j` on a settled run report the exit facts but cannot explain them, which is exactly the reconstruction the ledger exists to provide. Phase 7 worked around the log case narrowly by recording truncation as an output record in `events.jsonl` (`logs.record_truncation`); that is a point fix, not the general contract.

Proposed by phase bead sase-135.7 (epic sase-135) as a PROPOSED FOLLOW-UP note; filed by the sase-135 land agent on 2026-09-20. Out of scope for the epic because the V1 wire deliberately froze `schema_version: 1` once phase 1 landed, and persisting diagnostics changes the stored record shape in sase-core rather than the Python presentation layer this phase owned.

---

\## Feature proposal

Give ToolRun finish a durable diagnostics channel in ../sase-core/crates/sase_core/src/tool_run/ so the typed spawn-failure reason, stage-ingest diagnostics, and log-write facts survive on the stored record and surface through sase tool show / show -j, instead of being printed once and discarded by canonical_event.

It changes the sase-core V1 stored record and wire shape, which phase 1 of epic sase-135 deliberately froze at schema_version 1 before the later phases discovered these diagnostics; phase 7 could only work around the log case locally (logs.record_truncation in events.jsonl).

## Notes

[2026-09-24T20:10:08Z · sase-17p.land] Absorbed by epic sase-17p (plan decision 13). Acceptance verified by the sase-17p land agent at master 682089c84: (1) typed spawn-failure reason behind 127/126 is sent at finish (src/sase/tool/executor.py spawn_diagnostic -> finish diagnostics) and persisted — tests/tool/test_executor.py::test_finish_diagnostics_persist_spawn_and_truncation shows it in sase tool show RUN -j run.diagnostics; (2) stage-ingest diagnostics (ingestor.diagnostics) and (3) log-write facts (log_write_diagnostics) plus truncation are passed to finish_tool_run together; sase-core persists them (canonical_event no longer strips diagnostics, sase-17p.1 / core 9956773). tests/tool/test_settlement.py::test_persisted_diagnostics_render_in_show_json_and_human proves the show -j and human DIAG renderings. Both pass.

## Lineage

```mermaid
flowchart TD
    n0["sase-145: Persist ToolRun finish diagnostics in sase-core so a settled run can explain its own failure [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2i.final][1] | Lead E3/E4 research: check prerequisite/neighbor bead status and scope for landing criteria | 1 |
| read-by | [agent:research.2i.mus][2] | Research E3/E4: check ToolRun finish diagnostics bead that may overlap E3 triage | 1 |
| read-by | [agent:sase-17p.land][3] | Land sase-17p: check status of bead related to the epic | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2i.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2i.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17p.land/README.md

<!-- sase:referenced-by:end -->
