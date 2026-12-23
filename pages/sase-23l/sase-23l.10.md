# Bead: sase-23l.10 — Interrupt from the Add note dialog

[Bead Pages](../README.md) / [sase-23l](README.md) / sase-23l.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23i.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23i.plan.md) · **Assignee:** `sase-23l.10` · **Size:** small
**Created:** 2026-12-22 19:12:44 EST · **Closed:** 2026-12-23 09:15:27 EST
**Plan:** [202612/bead\_change\_messages.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_change_messages.md)

## Description

interrupt_tui: add the stop-the-monitor checkbox and the INTERRUPTED label to the TUI.

## Notes

[2026-12-23T14:12:34Z · sase-23l.10] PROPOSED FOLLOW-UP: tests/ace/tui/test_statistics_view_number_select_late_workers.py::test_picker_commit_ignores_late_footprint_card_after_tab_change is flaky — it compares the statistics range text, which holds the real time to the minute, before and after a wait, so it fails when the minute changes in between (08:55 became 08:56 in run 5025144372d5b38fb4456fffda057cbd). It passes alone. Pin the clock in that test file.

[2026-12-23T14:12:43Z · sase-23l.10] PROPOSED FOLLOW-UP: the symvision stage of just check fails in a workspace where sase-bob is not checked out — five pragmas in src/sase/agent/bead_binding.py and src/sase/bead/approved_launch.py are reported as not referenced by sase-bob. The clean base commit fails the same way, and it passes after `sase repo open sase-bob`. sase-221.4 (closed) met the same thing in the split_file macro. The check could open the linked repo itself, or say that this is the fix.

[2026-12-23T14:12:49Z · sase-23l.10] FOR sase-23l.11: docs/reference/work-units/bead-attachments.md now has one paragraph on the stop choice in the Add note dialog, beside the rest of that dialog, and the generated key and config pages list ace.keymaps.bead_note.toggle_interrupt. The monitor pages under docs/ do not mention the INTERRUPTED label yet.

[2026-12-23T14:13:15Z · sase-23l.10] The Add note dialog on the Beads pane now offers "Stop `just check` now (8m so far)" when the bead's agent is waiting on a monitor. It is off by default and Ctrl+R toggles it. Interrupted monitors read INTERRUPTED in the agent list and the monitor section.

How it works:
- The dialog opens at once and looks for a monitor in a thread. The choice appears only if there is one that `-i` would stop.
- Saving the note and stopping the monitor are two steps with a message each, because the stop can take 30 seconds. The second message is the same reply as `sase bead note -i`. A failed stop shows as an error; the note stays saved.
- The choice survives when the dialog reopens after an attachment problem.
- The key is `ace.keymaps.bead_note.toggle_interrupt`, a section of its own because Ctrl+R is already an app key.
- The label is written when an interrupted monitor settles, in place of the label its agent chose. So `sase monitor show` and every other reader get it too. The state stays `stopped`, and a stop that was not confirmed keeps its old label.

Beyond the plan:
- Ctrl+T, the dialog's attachment audience key, did nothing in the running app, because an open dialog hides the app's own keys. It works now.
- The dialog's hint line was cut off at the right edge, and an attachment error could push the buttons out of view. The dialog now grows to fit.
- The three --epic-symbol rows for this phase are gone. Two functions were folded into the dialog's wording and one is private.

Verified:
- 13 new tests plus extended ones: the dialog, its keys in the running app, the two-step save against a real bead store, and the label after real supervisors stop real commands.
- Four new or changed goldens, each inspected. The three new ones also match under TZ=UTC.
- Read-only against the three monitors running on this machine: each was named correctly in under half a second.
- `sase tool run -k check` (run 5025144372d5b38fb4456fffda057cbd) exited 1: 69723 tests passed and 1 failed, and symvision failed. Neither comes from this phase. The test fails when the clock's minute changes and passes alone. Symvision fails the same way on the clean base commit, and passes on this change once sase-bob is checked out. Both are noted above.
- Not run: a live agent restarted from the dialog. sase-23l.11 covers that.

[2026-12-23T14:15:27Z · sase-23l.10] Closed by explicit `sase stitch create -B close` after create_commit landed 7e9d4d992c ("feat(bead): stop a monitor from the Add note dialog"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-23l.10` if more work remains.

## Dependencies

- **Blocks:** [sase-23l.11](sase-23l.11.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [sase-23l.6](sase-23l.6.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [sase-23l.9](sase-23l.9.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23l.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.10/README.md) | [sase-23l.10](sase-23l.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7e9d4d9`](https://github.com/sase-org/sase/commit/7e9d4d992c5b74236893dc9a582a8791145d70ed) | feat(bead): stop a monitor from the Add note dialog | [sase-23l.10](sase-23l.10.md) | 2026-12-23 09:14:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23l.10][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-23l.11][2] | Need sibling phase notes and proposed follow-ups | 1 |
| read-by | [agent:sase-23l.6][3] | Sibling phase status and notes for the status phase | 1 |
| read-by | [agent:sase-23l.8][4] | Sibling phase status for the hook phase | 1 |
| read-by | [agent:sase-23l.9][5] | What the TUI phase needs from the interrupt API | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.10/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.11/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.8/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.9/README.md

<!-- sase:referenced-by:end -->
