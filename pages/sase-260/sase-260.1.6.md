# Bead: sase-260.1.6 — Configured projects in the Projects tab

[Bead Pages](../README.md) / [sase-260.1](sase-260.1.md) / sase-260.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-260--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-260.md) · **Assignee:** `sase-260.1.6` · **Size:** medium
**Created:** 2026-12-27 15:46:19 EST · **Closed:** 2026-12-29 06:17:06 EST
**Plan:** [202612/configured\_projects.md](https://github.com/sase-org/sase--plans/blob/main/202612/configured_projects.md)

## Description

projects_tab: show configured projects that are not set up here in the TUI Projects tab, with Enter to set one up.

## Notes

[2026-12-29T11:14:46Z · sase-260.1.6] Projects tab lists unregistered configured projects as their own row type (not ProjectRecordWire), loaded in a worker and rematched whenever records reload. Enter opens NewProjectModal(setup_project=...) at Review; leaving Configure closes the wizard because Source is never used. Verified: 7 new pane/wizard tests (real config + matcher), 3 new PNG goldens inspected, 47 related goldens unchanged, 303 existing Projects/New Project tests. ToolRun b21617fba1d1ebe9d14f9b863107228d: 12830 passed, 0 failed; red stages were a test-wait helper in my new test (fixed, then just lint and just fmt-check exit 0), symvision without a sase-bob checkout (passes once opened, same as the sase-260.1.2 note 2) and the release-cut-* temp leak tracked by sase-275. No epic symbols remain.

[2026-12-29T11:17:06Z · sase-260.1.6] Closed by explicit `sase stitch create -B close` after create_commit landed b47cc1db1e ("feat(tui): list configured projects that are not set up in the Projects tab"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-260.1.6` if more work remains.

## Dependencies

- **Depends on:** [sase-260.1.4](sase-260.1.4.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-260.1.7](sase-260.1.7.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-260.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.6/README.md) | [sase-260.1.6](sase-260.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`b47cc1d`](https://github.com/sase-org/sase/commit/b47cc1db1efa7b9d687b3d5a22a8e54df9f1b632) | feat(tui): list configured projects that are not set up in the Projects tab | [sase-260.1.6](sase-260.1.6.md) | 2026-12-29 06:16:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-260.1.4][1] | Check whether sibling phases note anything about this phase's work | 1 |
| read-by | [agent:sase-260.1.6][2] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-26s.1.land][3] | Landing sase-26s.1: is the red TUI import budget already recorded | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.6/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md

<!-- sase:referenced-by:end -->
