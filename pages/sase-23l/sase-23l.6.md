# Bead: sase-23l.6 — Tell the author whether the change was seen

[Bead Pages](../README.md) / [sase-23l](README.md) / sase-23l.6

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23i.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23i.plan.md) · **Assignee:** `sase-23l.6` · **Size:** medium
**Created:** 2026-12-22 19:12:43 EST
**Plan:** [202612/bead\_change\_messages.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_change_messages.md)

## Description

status: make edit replies say what happens next and show Saved, Shown, Read or Too late on the bead in the CLI and TUI.

## Notes

[2026-12-23T10:00:39Z · sase-23l.6] CONTRACT FOR sase-23l.9 AND sase-23l.10 (in progress, lands with this phase):
- src/sase/bead/changes/outlook.py: `bead_agent_outlooks([issue])[issue.id]` lists the agents on a bead, the assigned one first. An entry with state `monitoring` carries `.monitor`, the running MonitorRecord (id, label, started_at, artifacts_dir). It returns None when this machine's agent index cannot say.
- `watch_person_changes(beads_dir, ids)` before a write and `print_replies(watch, issues)` after it print what happens next. In handle_bead_note that call is the last line, so the offer of -i goes right after it.
- src/sase/bead/changes/delivery.py: `load_bead_delivery(beads_dir, issue)` gives Saved, Shown, Read or Too late for each note and edit.
- BeadSessionRecord now has `session_id`; `change_session_name(session_id)` gives the local agent name.

## Dependencies

- **Blocks:** [sase-23l.10](sase-23l.10.md) ◐ · ⧖ 2026-12-22
- **Depends on:** [sase-23l.4](sase-23l.4.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23l.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.6/README.md) | [sase-23l.6](sase-23l.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23l.5][1] | Need sibling phase status and notes for the gates phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.5/README.md

<!-- sase:referenced-by:end -->
