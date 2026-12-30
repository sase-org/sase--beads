# Bead: sase-27k.1.1 — Carry and query the target of a memory read in sase-core

[Bead Pages](../README.md) / [sase-27k.1](sase-27k.1.md) / sase-27k.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27k.plan.md) · **Assignee:** `sase-27k.1.1` · **Size:** medium
**Created:** 2026-12-29 13:13:45 EST · **Closed:** 2026-12-29 14:06:16 EST
**Plan:** [202612/cross\_project\_memory\_reads.md](https://github.com/sase-org/sase--plans/blob/main/202612/cross_project_memory_reads.md)

## Description

core: add the optional target fields to the memory-read wire, a query that returns every read of one project's memory, and the owning project on memory statistics.

## Notes

[2026-12-29T19:05:59Z · sase-27k.1.1] HANDOFF to readers (sase-27k.1.4): binding memory_target_reads_query(projects_dir, {"keys": [...], "home": bool}) returns {"rows": [{"event": <memory_audit_query event + optional target_project/target_kind/target_root>, "log_key": <project dir key of the log = the reader>}]}, newest first, once per id. Rows in the own logs without target_project are ALL returned, including reads of home notes, so credit home notes to home when summarizing; mixed batches can appear under both the project and home. Stats: memories[] rows now carry "owner", so the same note name read in two projects is now two rows; until lanes adds labels the Statistics pane shows them unlabelled.
PERF (real sase log, 30,127 rows, dev-update build, busy host): today read_memory_read_events = 465-484 ms; new binding = 547-560 ms; binding + _memory_event_from_wire per row = 1004-1076 ms. So building a MemoryReadEvent per row will miss the "no slower than today" budget. Parsing alone in Rust is ~245 ms; the rest is moving full rows into Python (interning dict keys did not help). Cross-log scanning adds only ~22 ms.

[2026-12-29T19:06:07Z · sase-27k.1.1] PROPOSED FOLLOW-UP: add a per-path memory-read summary binding to sase-core — the Memory panel only needs counts and the last read per path, and returning 30k full rows costs ~300 ms more than parsing them (~245 ms). Best done inside phase readers (sase-27k.1.4), whose load-time budget the full-row query cannot meet; drop this if readers already did it.

[2026-12-29T19:06:16Z · sase-27k.1.1] sase-core: MemoryReadWire carries target_project/target_kind/target_root (schema version stays 1), new memory_target_reads module and memory_target_reads_query binding, owner on memory activity counts. Verified with sase tool run check in sase-core (run 60a00f96c5c833990e46f7d74681b08d, exit 0) and against the real logs; load-time measurements for readers are in the handoff note. Pin left for readers, as planned.

## Dependencies

- **Blocks:** [sase-27k.1.4](sase-27k.1.4.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-27k.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.1/README.md) | [sase-27k.1.1](sase-27k.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@542a5e4`](https://github.com/sase-org/sase-core/commit/542a5e417c87f9854662791965881be10ff44787) | feat(memory-reads): carry and query the target of a memory read | [sase-27k.1.1](sase-27k.1.1.md) | 2026-12-29 14:07:01 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-27k.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-27k.1.4][2] | See what core landed | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.4/README.md

<!-- sase:referenced-by:end -->
