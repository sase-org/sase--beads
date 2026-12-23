# Bead: sase-23l.6 — Tell the author whether the change was seen

[Bead Pages](../README.md) / [sase-23l](README.md) / sase-23l.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23i.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23i.plan.md) · **Assignee:** `sase-23l.6` · **Size:** medium
**Created:** 2026-12-22 19:12:43 EST · **Closed:** 2026-12-23 06:54:51 EST
**Plan:** [202612/bead\_change\_messages.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_change_messages.md)

## Description

status: make edit replies say what happens next and show Saved, Shown, Read or Too late on the bead in the CLI and TUI.

## Notes

[2026-12-23T10:00:39Z · sase-23l.6] CONTRACT FOR sase-23l.9 AND sase-23l.10 (in progress, lands with this phase):
- src/sase/bead/changes/outlook.py: `bead_agent_outlooks([issue])[issue.id]` lists the agents on a bead, the assigned one first. An entry with state `monitoring` carries `.monitor`, the running MonitorRecord (id, label, started_at, artifacts_dir). It returns None when this machine's agent index cannot say.
- `watch_person_changes(beads_dir, ids)` before a write and `print_replies(watch, issues)` after it print what happens next. In handle_bead_note that call is the last line, so the offer of -i goes right after it.
- src/sase/bead/changes/delivery.py: `load_bead_delivery(beads_dir, issue)` gives Saved, Shown, Read or Too late for each note and edit.
- BeadSessionRecord now has `session_id`; `change_session_name(session_id)` gives the local agent name.

[2026-12-23T11:54:38Z · sase-23l.6] UPDATE TO THE CONTRACT IN NOTE 1: the only public lookup is `bead_agent_outlooks`; its result class is private. The Justfile keeps it with an --epic-symbol row on sase-23l.10. Drop that row as soon as sase-23l.9 or sase-23l.10 calls the function outside its module. FOR sase-23l.11: `sase bead show --help` explains Saved, Shown, Read and Too late; the pages under docs/ still need it.

[2026-12-23T11:54:45Z · sase-23l.6] PROPOSED FOLLOW-UP: two tracked flakes failed this phase's check (run 0c5508f79815f84392defa108d142360), nothing new to file — tests/llm_provider/test_subprocess_utf8_decode.py::test_stream_json_lines_dispatches_stderr_during_a_large_stdout_burst has the sase-1ht signature ('child never confirmed both pipes were written'), and tests/tool/test_admission.py::test_admitted_run_executes_its_child_once is sase-1xh. An earlier run (b3c2bd413cd90dc6c0e69148933e36b7) also hit sase-1us. All three files pass alone.

[2026-12-23T11:54:51Z · sase-23l.6] A person who changes a bead now reads what happens next, and can see on the bead how far each change got.

- After a person's note, update, close or open, a line below the usual reply says when the agent sees it: at its next sase command, when a named monitor finishes, when its next turn starts, after it gets an answer, or not at all because it finished. It also covers an agent on another machine and no agent. Only changes an agent must read get a line.
- `sase bead show` and the TUI bead detail show Saved, Shown, Read 18:26 or Too late on each note, with one line per agent when several follow the bead. A CHANGES section does the same for edits, closes and removed notes.
- The TUI's Add note message uses the same wording. It now waits for the write, so a failed note no longer reads as added.

Beyond the plan:
- If SASE has no read record for a running agent, the reply says it may not see the change. That is true today of every agent started before tracking landed.
- An agent on another machine leaves no trace here, so that reply says 'if it runs on another one'.
- No reply for a store inside the project repo or for close --no-push, because no agent can learn of the change yet.
- Bead note rendering now loads on first use, which offsets what this adds to the TUI's startup import budget.

Verified:
- 34 new tests, most running the real commands across two real clones with a real agent index, plus one new PNG golden. Looking at that golden exposed a clipped heading that hid the step in the TUI; fixed.
- The 13 existing bead goldens are unchanged, and the new one also matches under TZ=UTC.
- Read-only runs against live agents named their real monitors and elapsed times.
- `sase tool run -k check` on the merged tree (run 0c5508f79815f84392defa108d142360) exited 1: every lint and docs stage passed, 69648 tests passed and 2 failed. Both are tracked flakes and pass alone; see the note above.
- Not run: a real person's command against a live tracked agent. sase-23l.11 covers that.

## Dependencies

- **Blocks:** [sase-23l.10](sase-23l.10.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [sase-23l.4](sase-23l.4.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23l.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.6/README.md) | [sase-23l.6](sase-23l.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`44b706e`](https://github.com/sase-org/sase/commit/44b706e1fa42e27703fdc529f2a929adf95ff5db) | feat(bead): tell the author whether a bead change was seen | [sase-23l.6](sase-23l.6.md) | 2026-12-23 06:56:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23l.10][1] | What the status phase recorded for the TUI | 1 |
| read-by | [agent:sase-23l.11][2] | Need sibling phase notes and proposed follow-ups | 1 |
| read-by | [agent:sase-23l.5][3] | Need sibling phase status and notes for the gates phase | 1 |
| read-by | [agent:sase-23l.6][4] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-23l.8][5] | Sibling phase status for the hook phase | 1 |
| read-by | [agent:sase-23l.9][6] | Check whether the status phase's reply API has landed | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.10/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.11/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.6/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.8/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.9/README.md

<!-- sase:referenced-by:end -->
