# Bead: sase-23l.4 — Remind the agent at its next sase command

[Bead Pages](../README.md) / [sase-23l](README.md) / sase-23l.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23i.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23i.plan.md) · **Assignee:** `sase-23l.4` · **Size:** medium
**Created:** 2026-12-22 19:12:43 EST · **Closed:** 2026-12-23 02:10:43 EST
**Plan:** [202612/bead\_change\_messages.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_change_messages.md)

## Description

reminder: print the change notice after any sase command, in monitor follow-ups, and teach it in the worker prompts.

## Notes

[2026-12-23T07:10:11Z · sase-23l.4] CONTRACT FOR LATER PHASES:
- `SASE_AGENT_TURN_SESSION` holds the durable session ID and exists only while a provider runs (exported by `invoke_with_instructions`, so recovery turns get it too). It means "this is the agent's own command". The Claude hook can read it instead of resolving names. Runner and finalizer commands never have it.
- `SASE_AGENT_TURN_COMMAND_PID` names the outermost `sase` command of the turn. Both names start with `SASE_AGENT_`, so every agent, monitor and proc launch already strips them.
- `sase/main/bead_change_reminder.py` is the standard-library check. `_has_unread_changes` and `_ledger_paths` are the code for the hook script to mirror; a test pins the paths to core's.
- `sase.bead.changes.reminder.pending_change_reminder(session_id, bead_id)` returns the unread changes from the two ledger files. `.notice` is the full text, `.text` is full once and then one line, and `.mark_shown()` records it. It does not open the bead store: confirm with `session_bead_changes` before refusing anything.
- `render_change_notice` is the shared notice for refusals and interrupts. It says BEAD CANCELED only when the latest unread status change is a cancel.
- `change_session_id(name)` gives the session ID from a lane or turn name, for processes with no agent identity such as the monitor supervisor.
- `compose_followup_prompt(bead_change_notice=...)` puts the notice first. The follow-up marks it shown only once the agent has launched.
- `BeadSessionRecord` now exposes `shown`.
- `resolve_assigned_bead_id` moved to `sase/assigned_bead.py`, because importing `sase.bead` takes over 100 ms. The old import path still works.
- An agent already running when this lands gets no reminders until its next provider run on the new code.

[2026-12-23T07:10:20Z · sase-23l.4] PROPOSED FOLLOW-UP: two known flakes failed this phase's check, already tracked — (1) tests/core/test_disk_footprint_inventory.py::test_collect_disk_footprint_attributes_owned_paths_and_strays has the sase-21i signature (KeyError on home/forgotten-cargo-target with a populated CARGO_TARGET_DIR). New evidence: it also depends on load, because the 5 s scan budget runs out. With 4,854 entries it passed 6 of 6 later runs, and shrinking that budget on a clean export of base 047d72602f makes the same test fail with a KeyError on an earlier path. (2) test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads has the sase-20p signature (1 Macro, 5 InputArg); run alone it failed once in three with the DetailHeaderSummary signature sase-23l.3 noted.

[2026-12-23T07:10:28Z · sase-23l.4] PROPOSED FOLLOW-UP: `just check` fails symvision in a workspace that never opened sase-bob — five pragmas in agent/bead_binding.py and bead/approved_launch.py are checked against sase/repos/linked/sase-bob, which is not cloned automatically. The error blames the symbols, not the missing clone. `sase repo open sase-bob` fixes it; the recipe could open it or say so. sase-21z.2 and sase-21z.5 noted symvision failures on unmodified files that may be the same.

[2026-12-23T07:10:43Z · sase-23l.4] Every `sase` command an agent runs now ends with a notice when its bead has changes it has not read: in full the first time, then one line until it reads the bead. Monitor follow-ups lead with the same notice, and the phase, task and land prompts tell agents to read the change.

Verified:
- 28 tests, most running the real `main` in a child process: JSON output still parses; the notice comes last with the same exit code after success, failure, `sys.exit("message")` and a traceback; a nested `sase` call stays quiet; monitors, tool runs, marked helpers, people and finalizers never see it; a full disk or closed stream changes nothing, and an unwritten notice is not marked shown.
- Across two real clones: a person's note reminds the agent until a full read; its own notes and close do not; a compact read does not clear it.
- Monitor follow-ups: the change leads the prompt, is marked shown only if the agent launched, and a broken ledger does not stop the launch.
- Cost with nothing new: median 0.95 ms, maximum 1.42 ms over 40 runs with 2,000 seen events. Neither the bead package nor the Rust module loads.
- Real `sase` commands against a scratch state directory showed the full notice, then the short one.
- Not run: a live agent under a real provider. The prove phase covers that.
- `sase tool run check` (run 56aac21400f4beade1d1f1b9b90900b6) exited 1: every lint and docs stage passed, 69268 tests passed and 2 failed. Both are tracked flakes (sase-21i and sase-20p); see note 2.

[2026-12-23T09:04:01Z · sase-23l.4] Landed as f62ea16264 after one conflict repair with sase-23l.5. CORRECTIONS TO THE CONTRACT IN NOTE 1:
- render_change_notice returns a list of lines, as sase-23l.5 landed it. BeadChangeReminder.notice and .text are still strings. change_read_command stays public.
- SASE_AGENT_TURN_COMMAND_PID_ENV now lives in sase/main/bead_change_reminder.py, and SASE_BEAD_ID_ENV and SASE_PHASE_BEAD_ID_ENV in sase/assigned_bead.py (sase.bead.work_types still exports both). They left sase.env_contracts because the TUI loads that module at startup and the import budget was exceeded. SASE_AGENT_TURN_SESSION_ENV stays in sase.env_contracts.
Verified before the push: all 22 static stages of check and the full test lane (69425 passed), run side by side. After the push: 202 affected tests, mypy and the after-rebase import check, which had timed out in the host.
PROPOSED FOLLOW-UP: the TUI import budget test is red on master, 385 bytes over. 485c1d4aa4 alone passed the cap by 214 and this phase adds 171. Reported on bob-cli-13r.1.

## Dependencies

- **Depends on:** [sase-23l.3](sase-23l.3.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [sase-23l.6](sase-23l.6.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [sase-23l.8](sase-23l.8.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [sase-23l.9](sase-23l.9.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23l.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.4/README.md) | [sase-23l.4](sase-23l.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f62ea16`](https://github.com/sase-org/sase/commit/f62ea162644e6b0aa90b8bb76932c3fe123671d7) | feat(bead): remind the agent of bead changes after every sase command | [sase-23l.4](sase-23l.4.md) | 2026-12-23 03:59:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23l.11][1] | Need sibling phase notes and proposed follow-ups | 1 |
| read-by | [agent:sase-23l.4][2] | Conflict repair: understand phase 4 reminder intent vs phase 5 gates | 3 |
| read-by | [agent:sase-23l.5][3] | See whether the reminder phase already defined the shared notice | 2 |
| read-by | [agent:sase-23l.6][4] | Contract notes for the status phase | 2 |
| read-by | [agent:sase-23l.7][5] | Contract notes for later phases of the epic | 1 |
| read-by | [agent:sase-23l.8][6] | Sibling phase status for the hook phase | 1 |
| read-by | [agent:sase-23l.9][7] | Dependency phase notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.11/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.6/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.7/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.8/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.9/README.md

<!-- sase:referenced-by:end -->
