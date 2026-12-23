# Bead: sase-23l.9 — Stop a monitor and restart its agent with the note

[Bead Pages](../README.md) / [sase-23l](README.md) / sase-23l.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23i.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23i.plan.md) · **Assignee:** `sase-23l.9` · **Size:** medium
**Created:** 2026-12-22 19:12:44 EST · **Closed:** 2026-12-23 08:04:56 EST
**Plan:** [202612/bead\_change\_messages.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_change_messages.md)

## Description

interrupt: add sase bead note -i, a durable interrupt request, a confirmed kill, and exactly one follow-up.

## Notes

[2026-12-23T10:48:49Z · sase-23l.9] CONTRACT FOR sase-23l.10 AND sase-23l.6 (lands with this phase):
- src/sase/bead/changes/interrupt.py: `interruptible_monitor(issue)` returns the running or staged MonitorRecord that -i would stop, or None (no assigned agent waiting here, a held stage, or an epic launch by SASE). `monitor_command_name(monitor)` is the short command name for a label. `interrupt_for_note(issue, note)` does the whole job after the note is saved and published: it returns `.lines` to show and `.ok`. It blocks for seconds, so call it off the event loop. `issue.notes[-1]` right after the append is the note to pass.
- `interrupt_offer(issue)` is the line that offers -i. handle_bead_note prints it last, so with sase-23l.6 it follows print_replies.
- A settled monitor that was interrupted has `monitor_interrupt` in agent_meta.json and done.json (name: sase.monitor_interrupt.INTERRUPT_META_FIELD). `stopped: true` in it means the stop was confirmed: that is the one to label INTERRUPTED. `error` is set when it was not. monitor_state stays `stopped`.
- The two epic-symbol rows for sase-23l.10 in the Justfile go once the dialog uses both functions.

[2026-12-23T12:24:26Z · sase-23l.9] PROPOSED FOLLOW-UP: sase monitor stop, sase proc kills and timeouts can still leave a child running — both supervisors only force-kill the process group while its leader is alive, so a child that ignores SIGTERM after the leader exits survives and the monitor reads as stopped. This phase closes that gap for interrupts only, because the plan keeps sase monitor stop as it is. finish_interrupted_command in src/sase/monitor_interrupt.py has the check to reuse, and test_an_ordinary_stop_still_starts_nothing in tests/monitor/test_monitor_interrupt.py pins the current behavior.

[2026-12-23T13:04:56Z · sase-23l.9] `sase bead note -i` saves the note, stops the monitor the bead's assigned agent is waiting on, and starts that agent again with the change first. An ordinary note from a person now ends with a line that offers -i. `sase monitor stop` behaves as before.

How it works:
- The request is saved in the monitor's artifacts before anything is signalled, under the lock a settlement takes to decide its follow-up. A supervisor that dies partway is finished from it.
- After the command exits, the supervisor checks its whole process group, kills what is left after 5 seconds and records the result. If anything may still be running, the workspace is held, no agent starts, and the command says so and exits 1.
- The follow-up never runs a prepared completion. With no next step it is told to read the change and continue.
- A command that has not started is skipped. Agents cannot use -i, and SASE's own epic launches are left alone.

Beyond the plan:
- A command that finishes first but has no next step, or only a prepared completion, also restarts its agent. Otherwise that race would end with no follow-up, or with a commit the person had just tried to stop.
- A joined tool run must be over too, because it runs outside the monitor's own process group.
- After a machine restart no agent starts, as for every other monitor.

ADDITION TO THE CONTRACT IN NOTE 1: the result of `interrupt_for_note` also has `.left_alone`. When it is true nothing was stopped, so show the ordinary replies (`print_replies`) after its lines.

Verified:
- 15 tests stop real commands under the real supervisor, with only the agent launch faked: a command that ignores the polite stop, a child that outlives its leader, a stop racing a normal finish at four offsets with and without a next step, two interrupts at once, a prepared completion, a skipped command, and a supervisor killed with SIGKILL. Each started exactly one follow-up.
- 20 settlement and recovery tests, including a surviving process that keeps its workspace through later stale-claim cleanup, and 23 command tests, one of them end to end through a real monitor.
- `sase tool run check` passed (run 846f00ecd90630fbf0adc1f8c9418d85, exit 0) on top of sase-23l.6 and sase-23l.8.
- Not run: a live agent restarted under a real provider, and the staged case through a real host adoption. The skip test saves the request before the supervisor starts, which is the state adoption leaves.

## Dependencies

- **Blocks:** [sase-23l.10](sase-23l.10.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [sase-23l.4](sase-23l.4.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [sase-23l.7](sase-23l.7.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23l.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.9/README.md) | [sase-23l.9](sase-23l.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`6e1d134`](https://github.com/sase-org/sase/commit/6e1d134fc66dbffb7be97d751d80cd2d17ad52fc) | feat(bead): stop a monitor and restart its agent with a note | [sase-23l.9](sase-23l.9.md) | 2026-12-23 08:06:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23l.10][1] | What the interrupt API phase recorded for the TUI | 1 |
| read-by | [agent:sase-23l.11][2] | Need sibling phase notes and proposed follow-ups | 1 |
| read-by | [agent:sase-23l.6][3] | Sibling phase status and notes for the status phase | 1 |
| read-by | [agent:sase-23l.8][4] | Sibling phase status for the hook phase | 1 |
| read-by | [agent:sase-23l.9][5] | Check for changes to my bead | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.10/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.11/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.8/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.9/README.md

<!-- sase:referenced-by:end -->
