# Bead: sase-24c.1.3 — A dialog that says what will happen

[Bead Pages](../README.md) / [sase-24c.1](sase-24c.1.md) / sase-24c.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-24c.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-24c.plan.md) · **Assignee:** `sase-24c.1.3` · **Size:** medium
**Created:** 2026-12-23 19:43:08 EST · **Closed:** 2026-12-23 23:18:34 EST
**Plan:** [202612/agents\_tab\_bead\_notes.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_bead_notes.md)

## Description

dialog: show the bead's title, who sees the note and when, and a clear amber stop state, in a compact layout that never moves its buttons.

## Notes

[2026-12-24T04:18:12Z · sase-24c.1.3] For the proof phase: BeadNoteModal now takes find_bead (returns NoteTarget(title, checkout)), find_outlook and find_interrupt. In tests, patch sase.ace.tui.actions.bead_note_flow.find_bead_for_note (still returns (checkout, issue)) and sase.ace.tui.actions.bead_note_flow.find_note_outlook, and return a real Issue, because the dialog shows its title. The delivery line is #bead-note-outlook (NoteOutlookLine.text), the choice is #bead-note-interrupt, and the screen has the class -stops-monitor while it is ticked. InterruptChoice also carries the command and the agent.

[2026-12-24T04:18:23Z · sase-24c.1.3] PROPOSED FOLLOW-UP: check fails in a workspace that has no sase-bob clone — lint (symvision) reports that sase-bob "does not reference symbol" for five pragmas in src/sase/agent/bead_binding.py and src/sase/bead/approved_launch.py, when the real cause is that sase/repos/linked/sase-bob does not exist. Running sase repo open sase-bob fixes it. The recipe could open the clone or name the missing one. Related to sase-20b (stale symvision clones), but the cause is different.

[2026-12-24T04:18:34Z · sase-24c.1.3] The Add note dialog now shows the bead title, one line for who sees the note and when, and an amber stop state that renames the button to Add note & stop. It is 21 rows at 80x24 and 17 at 65x20, and no button moves. Verified: sase tool run check succeeded (run 467660a4c0fd735cbcfe7d2bb9a18d8b); all 14 tests/fakey/test_bead_change_e2e.py cases passed before a final change of the amber colour only; 8 dialog PNG goldens were inspected and match locally and with TZ=UTC; note_outlook gave the right line for the five real beads of this epic.

## Dependencies

- **Depends on:** [sase-24c.1.1](sase-24c.1.1.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [sase-24c.1.4](sase-24c.1.4.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-24c.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.3/README.md) | [sase-24c.1.3](sase-24c.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`eabd224`](https://github.com/sase-org/sase/commit/eabd224b012a5f2491b33c9d88b78120ef1bb1c9) | feat(ace): say who sees a bead note before it is added | [sase-24c.1.3](sase-24c.1.3.md) | 2026-12-23 23:20:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24c.1.3][1] | Check for changes before closing | 3 |
| read-by | [agent:sase-24c.1.4][2] | Context for phase proof sase-24c.1.4 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.4/README.md

<!-- sase:referenced-by:end -->
