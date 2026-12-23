# Bead: sase-23l.9 — Stop a monitor and restart its agent with the note

[Bead Pages](../README.md) / [sase-23l](README.md) / sase-23l.9

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23i.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23i.plan.md) · **Assignee:** `sase-23l.9` · **Size:** medium
**Created:** 2026-12-22 19:12:44 EST
**Plan:** [202612/bead\_change\_messages.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_change_messages.md)

## Description

interrupt: add sase bead note -i, a durable interrupt request, a confirmed kill, and exactly one follow-up.

## Notes

[2026-12-23T10:48:49Z · sase-23l.9] CONTRACT FOR sase-23l.10 AND sase-23l.6 (lands with this phase):
- src/sase/bead/changes/interrupt.py: `interruptible_monitor(issue)` returns the running or staged MonitorRecord that -i would stop, or None (no assigned agent waiting here, a held stage, or an epic launch by SASE). `monitor_command_name(monitor)` is the short command name for a label. `interrupt_for_note(issue, note)` does the whole job after the note is saved and published: it returns `.lines` to show and `.ok`. It blocks for seconds, so call it off the event loop. `issue.notes[-1]` right after the append is the note to pass.
- `interrupt_offer(issue)` is the line that offers -i. handle_bead_note prints it last, so with sase-23l.6 it follows print_replies.
- A settled monitor that was interrupted has `monitor_interrupt` in agent_meta.json and done.json (name: sase.monitor_interrupt.INTERRUPT_META_FIELD). `stopped: true` in it means the stop was confirmed: that is the one to label INTERRUPTED. `error` is set when it was not. monitor_state stays `stopped`.
- The two epic-symbol rows for sase-23l.10 in the Justfile go once the dialog uses both functions.

## Dependencies

- **Blocks:** [sase-23l.10](sase-23l.10.md) ◐ · ⧖ 2026-12-22
- **Depends on:** [sase-23l.4](sase-23l.4.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [sase-23l.7](sase-23l.7.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23l.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.9/README.md) | [sase-23l.9](sase-23l.9.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23l.8][1] | Sibling phase status for the hook phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.8/README.md

<!-- sase:referenced-by:end -->
