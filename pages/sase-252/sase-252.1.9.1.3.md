# Bead: sase-252.1.9.1.3 — Continue the paused agents

[Bead Pages](../README.md) / [sase-252.1.9.1](sase-252.1.9.1.md) / sase-252.1.9.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.9.md) · **Assignee:** `sase-252.1.9.1.3` · **Size:** medium
**Created:** 2026-12-28 23:53:03 EST · **Closed:** 2026-12-29 15:23:24 EST
**Plan:** [202612/tui\_reboot.md](https://github.com/sase-org/sase--plans/blob/main/202612/tui_reboot.md)

## Description

continue: add one key that continues all paused agents, word the recovery panel for a reboot, and join the reboot screen to the return line.

## Notes

[2026-12-29T20:23:04Z · sase-252.1.9.1.3] PROPOSED FOLLOW-UP: Refresh stale external Symvision inputs before the lint (already tracked by sase-20b) — check 143d8bd44aec3b36a83db24b6b958dd5 stopped on the same six sase-bob references that sase-252.1.9.1.2 recorded. Reopening the linked checkout (ea3c8af) fixed it with no source change.

[2026-12-29T20:23:11Z · sase-252.1.9.1.3] PROPOSED FOLLOW-UP: Two PNG tests are unstable under load — in a full just test-visual run (5a413ccd4cd54f8d9d92d2f9358c23a1), test_agent_session_and_lone_planner_color_png_snapshot and test_history_png_snapshot[tombstone-True-size0] differed on the first pass and matched their goldens on recapture. Neither draws anything this phase changed.

[2026-12-29T20:23:24Z · sase-252.1.9.1.3] Implemented one key (b on the Agents tab, in Details and in the palette) that continues every local reboot pause without a warning through a durable 'sase reboot resume --all' proc. Its request sets leave_warned, so unfinished commits and unsaved work are never continued by the key; the shell command keeps its tested behaviour and still includes them. rebase no longer fires outside Artifacts. The recovery panel takes the origin from the hijack record, says why the agent is paused and preselects Continue, or nothing when there is a warning. The reboot screen marks a fully settled cancellation as seen. Verified: check 0129c143132e2d140af31318bd816e55 passed on the final tree (lint, docs, plans, scoped tests); two agents cut off by a simulated crash continued through the real store, holds and admission with one key. All 1277 goldens compared: 2 created, 7 updated and inspected (2 of them were stale leader footers from phase 2). No epic symbols. No real reboot, sudo or agent pause.

## Dependencies

- **Depends on:** [sase-252.1.9.1.1](sase-252.1.9.1.1.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [sase-252.1.9.1.2](sase-252.1.9.1.2.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.9.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.3/README.md) | [sase-252.1.9.1.3](sase-252.1.9.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`74d3fff`](https://github.com/sase-org/sase/commit/74d3fffeecdc209578aff61a4f2a7a5142173dbd) | feat(tui): continue every agent a reboot paused with one key | [sase-252.1.9.1.3](sase-252.1.9.1.3.md) | 2026-12-29 15:25:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.9.1.3][1] | Check for changes before closing | 2 |
| read-by | [agent:sase-252.1.9.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.land/README.md

<!-- sase:referenced-by:end -->
