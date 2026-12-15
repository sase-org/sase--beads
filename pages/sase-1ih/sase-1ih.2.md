# Bead: sase-1ih.2 — Join fact on the ToolRun live glance (sase-core plus mirror)

[Bead Pages](../README.md) / [sase-1ih](README.md) / sase-1ih.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.43.linker.w0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.43.linker.w0.md) · **Assignee:** `sase-1ih.2` · **Size:** medium
**Created:** 2026-10-08 18:31:54 EDT
**Plan:** [202610/tools\_bg\_split\_tool\_run\_visibility.md](https://github.com/sase-org/sase--plans/blob/main/202610/tools_bg_split_tool_run_visibility.md)

## Description

core-glance-join: add optional `join_kind`/`join_id` to the sase-core live-glance wire (batch-loaded), cover it with binding tests, and mirror it on Python `ToolRunGlance`. Commit both repos in one declaration so the pin moves.

## Notes

[2026-10-08T23:13:55Z · sase-1ih.2] PROPOSED FOLLOW-UP: sase-core full check hit known flake sase-15g (3 gateway fleet deadline failures: 504s + snapshot_refresh timeout), all pass in isolation; no action for this phase

## Dependencies

- **Blocks:** [sase-1ih.4](sase-1ih.4.md) ◐ · ⧖ 2026-10-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1ih.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ih.2.md) | [sase-1ih.2](sase-1ih.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@8011705`](https://github.com/sase-org/sase-core/commit/8011705afbe70b621d1e9e782669504408b707d0) | feat(tool-run): add join\_kind/join\_id to live-glance wire with binding tests (sase-1ih.2) | [sase-1ih.2](sase-1ih.2.md) | 2026-10-08 20:15:55 EDT |
| sase | [`56db770`](https://github.com/sase-org/sase/commit/56db770496a735c994df4693468c841f00427a27) | feat(tool-run): mirror join\_kind/join\_id on ToolRunGlance with probe coverage (sase-1ih.2) | [sase-1ih.2](sase-1ih.2.md) | 2026-10-08 20:20:48 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ih.2--1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1kj.2][2] | Need coordination status for ToolRun live glance overlap | 1 |
| read-by | [agent:sase-1ou.6.land--3][3] | Verify newer phase evidence and absorbed node aliases before closing dormant flake reports | 1 |
| read-by | [agent:sase-1sd.3][4] | Need live example beads and sase-1ra.8 scope so monitor-ownership does not merge staged-monitor repair | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ih.2.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1kj.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.3/README.md

<!-- sase:referenced-by:end -->
