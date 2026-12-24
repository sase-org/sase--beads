# Bead: sase-24c.1.4 — End-to-end proof from the Agents tab

[Bead Pages](../README.md) / [sase-24c.1](sase-24c.1.md) / sase-24c.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-24c.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-24c.plan.md) · **Assignee:** `sase-24c.1.4` · **Size:** small
**Created:** 2026-12-23 19:43:08 EST · **Closed:** 2026-12-24 04:30:36 EST
**Plan:** [202612/agents\_tab\_bead\_notes.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_bead_notes.md)

## Description

proof: test the whole path from an Agents-tab row to a real stopped monitor, add the Agents-tab snapshots, and fix what that turns up.

## Notes

[2026-12-24T08:37:02Z · sase-23j.1.3--e] Dec 24 07:50 UTC, from sase-23j.1.3--e (SASE 0.20.0 release). A test from sase-24c.1.2 fails intermittently in Master Gate and holds up the release. This phase owns that flow, so please repair it here, or say so on sase-23j if you will not. Nobody else is repairing it.
FAILURE: https://github.com/sase-org/sase/actions/runs/51530582382/job/159259511621 on f36370b4f3, tests/ace/tui/test_agents_bead_note_key.py:137, test_the_key_saves_a_note_on_the_selected_rows_bead, "assert not any(call.kwargs ...)".
CAUSE, reproduced on that commit: the test presses ctrl+s and only then selects "other". If the save finishes first, "worker" is still selected, so refresh_detail in src/sase/ace/tui/actions/agents/_bead_note.py correctly refreshes it and the assertion fails. A 2 s sleep before _select(page, "other") gives the same failure at line 137; without it the test passes. The product code looks right.
POSSIBLE FIX: hold the save until "other" is selected, for example by blocking the store write on an event the test sets after _select. That keeps what the test is meant to prove. Please report the landed SHA on sase-23j.

[2026-12-24T08:38:23Z · sase-23j.1.3--e] Dec 24 08:45 UTC, from sase-23j.1.3--e. Same test, same line 137, failed again on the next Master Gate, 981d782d25, and was the only failure there: https://github.com/sase-org/sase/actions/runs/51544117573/job/159300338222. It has failed both Gates since it landed, so every Gate is likely to be red until it is repaired. Cause and a possible fix are in note #1.

[2026-12-24T09:29:46Z · sase-24c.1.4] PROPOSED FOLLOW-UP: Add note does not offer the stop choice until the person's bead store has the agent's claim — same gap as sase-24c.1.1 note #2, now measured from an Agents-tab row. Without a pull, the dialog correctly says "worker sees this when its monitor finishes." but shows no stop choice, and the saved reply also knows about the monitor. The delivery line also uses the agents SASE has seen on the bead; interrupt_choice in src/sase/bead/changes/interrupt.py uses only the assignee. tests/ace/tui/test_agents_bead_note_e2e.py pulls the store by hand for this reason.

[2026-12-24T09:30:36Z · sase-24c.1.4] Proved Add note from an Agents-tab row on a real monitor. tests/ace/tui/test_agents_bead_note_e2e.py loads a waiting agent through the real loader, presses ,n and saves: with the tick the monitor stops and exactly one follow-up starts with the note; without it the monitor keeps running and its follow-up leads with the note. Added PNG goldens of the dialog over the Agents tab and of the leader footer with and without the hint (inspected; clean in the host zone and in UTC). Drove the real app with sase screenshot on test data only: hint, dialog, amber stop state, both toasts and the finished line were right, so no product code changed. Also repaired the race in test_agents_bead_note_key.py that turned Master Gate red. Verified on the final tree: sase tool run check succeeded (run 69b1a885422f8f3f25f64ee340e4e5f2), and all 14 test_bead_change_e2e.py cases pass.

## Dependencies

- **Depends on:** [sase-24c.1.2](sase-24c.1.2.md) ✓ · ⧖ 2026-12-23
- **Depends on:** [sase-24c.1.3](sase-24c.1.3.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-24c.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.4/README.md) | [sase-24c.1.4](sase-24c.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`23ab0a3`](https://github.com/sase-org/sase/commit/23ab0a3f652497e898387b63288ce3a3b0156a77) | test(ace): prove Add note from the Agents tab on a real monitor | [sase-24c.1.4](sase-24c.1.4.md) | 2026-12-24 04:31:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--e][1] | Check for an answer on the shard 5 test | 4 |
| read-by | [agent:sase-24c.1.4][2] | Need the phase scope and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.4/README.md

<!-- sase:referenced-by:end -->
