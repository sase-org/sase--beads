# Bead: sase-1ih — tools: / bg: top-bar split and ⚒ tool-run visibility in tribes and clans

[Bead Pages](../README.md) / sase-1ih

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.43.linker.w0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.43.linker.w0.md) · **Assignee:** `sase-1ih.land`
**Created:** 2026-10-08 18:31:54 EDT
**Plan:** [202610/tools\_bg\_split\_tool\_run\_visibility.md](https://github.com/sase-org/sase--plans/blob/main/202610/tools_bg_split_tool_run_visibility.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/tools_bg_split_tool_run_visibility.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-1yp][2] | In-progress epic touches ToolRun glance surfaces and test_ace_png_snapshots_tool_runs_header.py; coordinate to avoid colliding edits and golden churn |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/tools_bg_split_tool_run_visibility.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yp/README.md

<!-- sase:links:end -->

## Description

The top bar tells the truth: a `tools:` group shows every live `sase tool` run on the machine with the ⚒ identity (ledger-sourced, fresh on every tab, never a false zero), and `bg:` shows only the TUI's own background procs. Each run is drawn exactly once. Every Agents-tab surface (concrete rows, session containers, local clan rows, tribe titles including rail and collapsed titles, and selection headers) shows ⚒ where the work is happening.

## Notes

[2026-10-30T08:44:55Z · sase-1ou.6.land--3] DISCOVERED ISSUE relayed by sase-1ou.6.land--3: both scheduled Full CI 40976564464/f94ad24a4a and 41011050293/20dc76bd09 fail tests/ace/tui/visual/test_ace_png_snapshots_tool_runs_header.py::test_tool_runs_header_chips_png_snapshots at line138 waiting for the header state. Complete capture logs and manifests contain this same failing node (both runs: 7 failed, 1397 passed, 1 skipped). The latest change to this test is this epic's c04b04d9e6 (sase-1ih.3), which moved patch_startup_loaders ahead of seeding because the helper clears the glance snapshot. The header tools/bg split is this epic's scope, so record this residual acceptance evidence here rather than creating a duplicate unrelated task. The source is untouched by the Files repair. CI artifact ids 12944447782 and 12959522056 retain full manifests/capture logs; console output truncates the failure. Investigate current seed/loader ownership and actual header state before changing waits or goldens.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1ih.1](sase-1ih.1.md) | Tool-run proc facts (session stamping and join tags) | ✓ closed | small | 2026-10-08 | 1 | 1 |
| [sase-1ih.2](sase-1ih.2.md) | Join fact on the ToolRun live glance (sase-core plus mirror) | ◐ in_progress | medium | 2026-10-08 | 1 | 2 |
| [sase-1ih.3](sase-1ih.3.md) | Top-bar tools and bg split with tab-independent glance refresh | ✓ closed | medium | 2026-10-08 | 1 | 1 |
| [sase-1ih.4](sase-1ih.4.md) | Agents-tab attribution index and container rollups | ◐ in_progress | medium | 2026-10-08 | 0 | 0 |
| [sase-1ih.5](sase-1ih.5.md) | Tribe titles, rail titles, clan and tribe headers, docs and help | ◐ in_progress | medium | 2026-10-08 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1ih: tools: / bg: top-bar split and ⚒ tool-run visibility in tribes and clans [in_progress]"]
    n1["sase-1ih.1: Tool-run proc facts (session stamping and join tags) [closed]"]
    n2["sase-1ih.2: Join fact on the ToolRun live glance (sase-core plus mirror) [in_progress]"]
    n3["sase-1ih.3: Top-bar tools and bg split with tab-independent glance refresh [closed]"]
    n4["sase-1ih.4: Agents-tab attribution index and container rollups [in_progress]"]
    n5["sase-1ih.5: Tribe titles, rail titles, clan and tribe headers, docs and help [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1ih.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ih.1/README.md) | [sase-1ih.1](sase-1ih.1.md) | 1 |
| [bbugyi200.athena.sase-1ih.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ih.2.md) | [sase-1ih.2](sase-1ih.2.md) | 2 |
| [bbugyi200.athena.sase-1ih.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ih.3.md) | [sase-1ih.3](sase-1ih.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`285da82`](https://github.com/sase-org/sase/commit/285da8234afd53ec70f46e55c9c18cbb252e486c) | feat(tool-proc): stamp sessions, tag monitor joins, follow runs in procs pane | [sase-1ih.1](sase-1ih.1.md) | 2026-10-08 19:39:18 EDT |
| sase-core | [`sase-core@8011705`](https://github.com/sase-org/sase-core/commit/8011705afbe70b621d1e9e782669504408b707d0) | feat(tool-run): add join\_kind/join\_id to live-glance wire with binding tests (sase-1ih.2) | [sase-1ih.2](sase-1ih.2.md) | 2026-10-08 20:15:55 EDT |
| sase | [`56db770`](https://github.com/sase-org/sase/commit/56db770496a735c994df4693468c841f00427a27) | feat(tool-run): mirror join\_kind/join\_id on ToolRunGlance with probe coverage (sase-1ih.2) | [sase-1ih.2](sase-1ih.2.md) | 2026-10-08 20:20:48 EDT |
| sase | [`c04b04d`](https://github.com/sase-org/sase/commit/c04b04d9e6a493c9182c44737ff3ca6cb9ff15bf) | feat(ace-tui): split top-bar tools/bg indicators with privatized carriers | [sase-1ih.3](sase-1ih.3.md) | 2026-10-08 23:50:23 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ih.1][1] | Need parent epic DECISIONS and phase scope | 2 |
| read-by | [agent:sase-1ih.3--3][2] | Honor epic DECISIONS | 1 |
| read-by | [agent:sase-1ou.6.land--3][3] | Verify causal ownership of the repeated tools/bg header visual timeout introduced by c04b04d9e6 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ih.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ih.3.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
