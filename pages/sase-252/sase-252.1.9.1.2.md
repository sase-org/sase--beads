# Bead: sase-252.1.9.1.2 — What came back

[Bead Pages](../README.md) / [sase-252.1.9.1](sase-252.1.9.1.md) / sase-252.1.9.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.9.md) · **Assignee:** `sase-252.1.9.1.2` · **Size:** medium
**Created:** 2026-12-28 23:53:02 EST · **Closed:** 2026-12-29 01:07:27 EST
**Plan:** [202612/tui\_reboot.md](https://github.com/sase-org/sase--plans/blob/main/202612/tui_reboot.md)

## Description

return: show one line above the agent list after a restart until it is dealt with, and a Details view that lists each agent with its reason and jumps to it.

## Notes

[2026-12-29T05:11:07Z · sase-252.1.9.1.2] PROPOSED FOLLOW-UP: Reserve readable space for the Agents detail panel on narrow terminals — the 80×24 reboot screenshots show the existing agent list taking about 71 columns and wrapping the right-hand title and content one character per line. The restart line and its Details modal fit. Check agent_list_column_width and the separate list/rail layouts.

[2026-12-29T06:05:27Z · sase-252.1.9.1.2] PROPOSED FOLLOW-UP: Refresh stale external Symvision inputs (tracked by sase-20b) — check 3a445048a6a8945e5a570fa98a51001f and a clean archive of base 81c991868a produced the same six missing sase-bob references in host_completion.py, bead_binding.py and approved_launch.py. Opening the linked checkout at 1c7dc0e restored the references.

[2026-12-29T06:07:27Z · sase-252.1.9.1.2] Implemented the local restart line and live ,b Details, exact-turn navigation, off-thread token refresh and persistent acknowledgments for Details and settled CLI rollback. The continuation phase can use app._reboot_summary.rows (turn directory, AgentStatus), RebootStore.mark_seen and RebootResult.restart_id. Verified 170 focused tests, 8 inspected PNGs at 80 and 120 columns matching locally and in UTC, docs build and links, SASE validation and committed plans. No epic symbols. Repository check stopped on the six sase-20b errors reproduced on clean 81c991868a and recorded in note 2. Symvision passed against the refreshed linked checkout after making two helpers private. No real reboot or agent pause.

## Dependencies

- **Blocks:** [sase-252.1.9.1.3](sase-252.1.9.1.3.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.9.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.2/README.md) | [sase-252.1.9.1.2](sase-252.1.9.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`4456040`](https://github.com/sase-org/sase/commit/4456040133a1a0e033c579590429cb6ab453c41f) | feat(tui): show local reboot recovery and jump to affected agent turns | [sase-252.1.9.1.2](sase-252.1.9.1.2.md) | 2026-12-29 01:11:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.9.1.2][1] | Review current phase notes, including the narrow layout proposal, before closing | 3 |
| read-by | [agent:sase-252.1.9.1.3][2] | prior phase notes | 1 |
| read-by | [agent:sase-252.1.9.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.land/README.md

<!-- sase:referenced-by:end -->
