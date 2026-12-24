# Bead: sase-24c.1.1 — Shared, loss-proof note flow

[Bead Pages](../README.md) / [sase-24c.1](sase-24c.1.md) / sase-24c.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-24c.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-24c.plan.md) · **Assignee:** `sase-24c.1.1` · **Size:** medium
**Created:** 2026-12-23 19:43:07 EST · **Closed:** 2026-12-23 21:16:39 EST
**Plan:** [202612/agents\_tab\_bead\_notes.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_bead_notes.md)

## Description

flow: move the Add note flow out of the Beads pane into a module any tab can call, and fix the bugs that lose a note, lose a save result or stop the wrong monitor.

## Notes

[2026-12-24T02:16:11Z · sase-24c.1.1] For the next phases: call open_bead_note(app, project_key, bead_id, after_save=...) from src/sase/ace/tui/actions/bead_note_flow.py; it needs no Beads pane. Drafts, the save queue, the failed-save path and cache forgetting live behind it. BeadNoteModal now takes find_bead and find_interrupt callables that run in one worker, and interrupt_choice returns InterruptChoice(monitor_id, text). In tests, patch sase.ace.tui.actions.bead_note_flow.find_bead_for_note.

[2026-12-24T02:16:27Z · sase-24c.1.1] PROPOSED FOLLOW-UP: Add note can miss a stop choice while the primary bead store has not received the agent claim — the dialog reads the assignee from the primary checkout store, and `sase bead sync` with nothing local to push did not pull the claim in the fakey world (the note itself still publishes and finds the agent). The behavior predates this phase; tests/fakey/test_bead_change_e2e.py pulls the store by hand for that reason.

[2026-12-24T02:16:39Z · sase-24c.1.1] Moved Add note into bead_note_flow.py, callable from any tab; the Beads pane N is its first caller. Fixed every bug in the plan table and implemented keep_draft = yes. Verified: sase tool run check succeeded (run 6415c8756e21f206ab646671c1f8be97), all 14 tests/fakey/test_bead_change_e2e.py cases pass, and the Add note dialog PNG golden is unchanged.

## Dependencies

- **Blocks:** [sase-24c.1.2](sase-24c.1.2.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [sase-24c.1.3](sase-24c.1.3.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-24c.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.1/README.md) | [sase-24c.1.1](sase-24c.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`4927c68`](https://github.com/sase-org/sase/commit/4927c68f453ceba9151bcc9ea0a6e4025c3d9884) | feat(ace): add bead notes from any tab without losing text | [sase-24c.1.1](sase-24c.1.1.md) | 2026-12-23 21:18:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24c.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-24c.1.2][2] | What landed in the prior phase | 1 |
| read-by | [agent:sase-24c.1.3][3] | Need what phase 1 landed | 1 |
| read-by | [agent:sase-24c.1.4][4] | Context for phase proof sase-24c.1.4 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.4/README.md

<!-- sase:referenced-by:end -->
