# Bead: sase-23l.7 — Give an agent one retry, then log or fail the run

[Bead Pages](../README.md) / [sase-23l](README.md) / sase-23l.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23i.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23i.plan.md) · **Assignee:** `sase-23l.7` · **Size:** medium
**Created:** 2026-12-22 19:12:44 EST · **Closed:** 2026-12-23 04:49:58 EST
**Plan:** [202612/bead\_change\_messages.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_change_messages.md)

## Description

recovery: add the single bead-change recovery turn, the finishing cutoff, and the observe and enforce outcomes.

## Notes

[2026-12-23T09:49:13Z · sase-23l.7] CONTRACT FOR LATER PHASES:
- `sase.bead.changes.unread.start_finishing(session, cwd=)` syncs once (10 s limit), saves the unread events as the cutoff and returns them. An empty cutoff is saved too, so `record.cutoff` is None only while the session is still working. FOR sase-23l.6: once `cutoff` is set, an unread event outside it is Too late.
- `BeadSessionRecord.cutoff` is the set of event IDs. `has_cutoff` still works.
- Once a cutoff exists, `unread_bead_changes` and so every refusal count only the events in it. That covers the request in sase-23l.5's note.
- A turn with a staged handoff or a hijack saves no cutoff, so the session's next turn inherits the change as unread.
- `finalizers/bead_change_recovery.py` runs the extra turn, before the declaration check and also for a plan with no finalizers. Its purpose is `bead_change_recovery`, and `bead_change_recovery_prompt.md` in the run's artifacts marks it as used.
- The setting is `bead.changes.enforcement`, read by `sase.bead.changes.enforcement`. It is not in `sase.bead.config` because the TUI imports that at startup.
- FOR THE LAND AGENT: under observe, each ignored change adds a `would_fail` record to ~/.sase/logs/bead_changes.jsonl with the run, session, bead and event IDs. That file is what the week's review reads.
- FOR sase-23l.11: the cases to prove end to end with real processes are in tests/test_bead/test_bead_changes_recovery.py, which calls the real controller with an in-process provider.

[2026-12-23T09:49:21Z · sase-23l.7] PROPOSED FOLLOW-UP: master is over the TUI import budget — tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails on clean origin/master (779580b906) at 11,367,334 bytes against the 11,366,949 cap. Since f95441ebd9 the growth is sase.bead.model +337 (485c1d4aa4), sase.main.entry +89 and sase.env_contracts +53 (f62ea16264), and sase.bead._project_mutations_* +137. This phase lowers the total by 83 bytes. The triage names sase-1ai, but that bead tracks CPU time, not this deterministic overrun; sase-1uv tracked an earlier overrun and is closed.

[2026-12-23T09:49:58Z · sase-23l.7] An agent that ends its turn without reading a change to its bead now gets one extra turn to read it, act on it and declare again. If it still ignores the change, `bead.changes.enforcement` decides: `observe` (the default) logs a `would_fail` record, shows it in `sase final status` and lets the run finish; `enforce` fails the run with code `bead_changes_unread` before anything is committed. Changes that arrive after finishing starts are too late and never hold a run back.

Beyond the plan:
- `enforce` also reopens a bead its agent had already closed when the run had nothing to commit. Failed-run recovery used to skip that case.
- If the extra turn crashes before doing anything, the change counts as ignored. If it crashes after reading or editing, or the user stopped it, the run fails, because finishing could commit half-done edits.
- The new invocation purpose needed a sase-core change, so sase-core has a commit too.

Verified:
- 36 new tests in test_bead_changes_recovery.py drive the real controller across two real clones: both settings, exactly one extra turn for an agent that ignores everything, a combined missing declaration, a change during the extra turn, no automatic restart, staged handoffs, hijacks, an unreadable store, and no note text in any record. The provider is an in-process fake; no real model or runner process ran this.
- `sase tool run check` passes in sase-core.
- `sase tool run -k check` in sase: every lint gate passes and 69,535 tests pass. One fails, the TUI import budget, which clean origin/master also exceeds (see the PROPOSED FOLLOW-UP note).

## Dependencies

- **Depends on:** [sase-23l.5](sase-23l.5.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [sase-23l.9](sase-23l.9.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23l.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.7/README.md) | [sase-23l.7](sase-23l.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@d471085`](https://github.com/sase-org/sase-core/commit/d471085c6bad5aa71918762507d2337ca1be6ee4) | feat(instructions): accept the bead\_change\_recovery purpose | [sase-23l.7](sase-23l.7.md) | 2026-12-23 04:51:40 EST |
| sase | [`45b09b8`](https://github.com/sase-org/sase/commit/45b09b890e47f2364e789cf505fe1dfbac8d47cc) | feat(finalizers): give an agent one more turn to read bead changes | [sase-23l.7](sase-23l.7.md) | 2026-12-23 04:53:16 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--1][1] | Make sure sase-23l.7 has not already picked up the startup import repair | 1 |
| read-by | [agent:sase-23l.11][2] | Need sibling phase notes and proposed follow-ups | 1 |
| read-by | [agent:sase-23l.5][3] | Need sibling phase status and notes for the gates phase | 1 |
| read-by | [agent:sase-23l.6][4] | Contract notes for the status phase | 2 |
| read-by | [agent:sase-23l.7][5] | Check my own bead for new notes before closing | 3 |
| read-by | [agent:sase-23l.8][6] | Sibling phase status for the hook phase | 1 |
| read-by | [agent:sase-23l.9][7] | Dependency phase notes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.11/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.6/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.7/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.8/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.9/README.md

<!-- sase:referenced-by:end -->
