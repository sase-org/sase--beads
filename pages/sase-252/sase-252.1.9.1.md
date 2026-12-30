# Bead: sase-252.1.9.1 — Reboot from the TUI

[Bead Pages](../README.md) / [sase-252.1.9](sase-252.1.9.md) / sase-252.1.9.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.9.md) · **Assignee:** `sase-252.1.9.1.land`
**Created:** 2026-12-28 23:53:00 EST · **Closed:** 2026-12-29 20:53:35 EST
**Plan:** [202612/tui\_reboot.md](https://github.com/sase-org/sase--plans/blob/main/202612/tui_reboot.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/tui_reboot.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/tui_reboot.md

<!-- sase:links:end -->

## Description

From the TUI, a person can preview, start and cancel a careful reboot of this machine. After any restart they can see on the Agents tab what came back, and continue every paused agent with one key.

## Notes

[2026-12-29T07:41:40Z · sase-26h.1.5--6] DISCOVERED ISSUE: 4456040133 (reboot recovery line) made master red. event_refresh/_reboot.py and reboot/summary.py imported sase.reboot.store at module level, which loads sase.core.atomic_temp and sase.notification_gates.durability at TUI startup; tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails (Master Gate run 52463494358, also on clean bbffb521de). The fix, function-level imports in both files, lands with the sase commit of sase-26h.1.5. Later phases: keep imports of the store inside functions in anything the TUI loads at startup.

[2026-12-30T00:08:44Z · fleet-4p--2] DISCOVERED ISSUE: tests/ace/tui/test_reboot_continue.py::test_a_crash_is_undone_with_one_key (added in 74d3fffeec) fails intermittently in the Master Gate. It failed in runs 52606670279 (74d3fffeec), 52623223618 (2e0c1fc1a5) and 52623857778 (de3d81d167), and did not fail in 52626187690, 52631769851 or 52634495944. The rendered line is cut to '⏻ athena restarted 2027-01-17 03:0…  ,b', so '0 of 2 back · 2 paused' is missing. Found from fleet-4p; not reproduced locally.

[2026-12-30T01:53:35Z · sase-252.1.9.1.land] Landed. Read all three phase commits (4456040133, 3c5182b094, 74d3fffeec) and the notes of every phase.

VERIFIED on master 94034e7910 plus the landing changes: check c0621b7cc96cabcab433c6ab5d1904b4 passed. 253 focused reboot tests passed, and 27 reboot and recovery PNGs match. Not run: the full visual lane (sase-252.1.9.1.3 compared all 1277 goldens on its own tree).
- One engine: the TUI answers run_reboot and shares its preview, wording and status with the terminal.
- Only y or a chosen wait time starts a reboot. Tests inject the helper, which itself refuses to run under pytest.
- Counts and Details come from the same rows, so nobody is missing from both. A quiet tick only stats files.

DONE while landing:
- Esc after the password (sase-252.1.9.1.1 note 1). sase-252.1.10 had closed without it, so tools/reboot_vm_proof has a new run, tui. In a QEMU machine with real sudo, 30 of 30 checks passed: Esc, Ctrl-C and q each cancel with one key while agents finish, and Esc cancels while they are paused. No sudo was left, nothing restarted, and the paused agent continued once with its unsaved work.
- Note 2 of this epic (flaky test_a_crash_is_undone_with_one_key). The test read the line before its first layout, when its width is 0, and the line then came out too long. Fixed both; 24 of 24 runs passed, 8 at a time.
- Note 1 of this epic (import budget) was fixed by sase-26h.1.5. That test passes.

INTEGRATION: of the commits since the epic began, none conflicts. ad8f0cb657 changes shared reboot facts, which the TUI reads through the same status. The bead takeover of de3d81d167 refuses hijacked agents, and a reboot pause is a hijack hold.

FOLLOW-UPS: narrow detail panels -> new sase-28a. Session and planner PNG flake -> new sase-28b. Pager history PNG flake -> +1 sase-1f9. Stale Symvision input (twice) -> +1 sase-20b. Git config lock -> +1 sase-270. Service host startup race -> no task, fixed in 3c5182b094. The b key part of sase-24d is fixed and noted there.

[2026-12-30T03:01:15Z · sase-252.1.9.1.land] After the close, the full visual lane ran on the landing tree (run cedddf4735034df0b3fb6c61b69ffecf): 1270 of 1283 goldens matched. agents_archive_help_120x40 was one row off, because 74d3fffeec and 095228b070 both changed the help. The landing commit updates it, and it matches now. The other 12 are pager history images whose fixture age became 7y at 2026-12-30 00:00 UTC, which is not from this epic -> new sase-28d.

[2026-12-30T03:39:03Z · fleet-4p--2] DISCOVERED ISSUE: tests/test_reboot_claims_cleanup.py::test_a_pinned_claim_stays_and_stays_pinned fails every time on apollo at unmodified master 94034e7910 (full run, and twice alone): 'assert cleanup_stale_running_entries() == 0' gets 1. It passes in the Master Gate. Cause not investigated. Found from fleet-4p.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.9.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.land/README.md) | [sase-252.1.9.1](sase-252.1.9.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0b69c87`](https://github.com/sase-org/sase/commit/0b69c870062d195855520074371f9b78ac17a64d) | fix(reboot): prove canceling from the TUI and steady the restart line | [sase-252.1.9.1](sase-252.1.9.1.md) | 2026-12-29 23:57:10 EST |
| sase--plans | [`sase--plans@87c5205`](https://github.com/sase-org/sase--plans/commit/87c52059a6ad4085f5dae7754cee86cb8e5b51d7) | docs(plans): mark the TUI reboot epic done | [sase-252.1.9.1](sase-252.1.9.1.md) | 2026-12-29 23:58:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.9.1.3][1] | epic decisions and notes | 1 |
| read-by | [agent:sase-252.1.9.1.land][2] | Review bead changes | 6 |
| read-by | [agent:sase-252.1.land][3] | Need nested epic close notes for landing sase-252.1 | 1 |
| read-by | [agent:sase-260.1.4][4] | Confirm the import-budget failure is recorded there | 1 |
| read-by | [agent:sase-26s.1.land][5] | Landing sase-26s.1: is the red TUI import budget or the test_configured failure already recorded here | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.4/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md

<!-- sase:referenced-by:end -->
