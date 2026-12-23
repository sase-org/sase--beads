# Bead: sase-23l.5 — Refuse to finish while changes are unread

[Bead Pages](../README.md) / [sase-23l](README.md) / sase-23l.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23i.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23i.plan.md) · **Assignee:** `sase-23l.5` · **Size:** medium
**Created:** 2026-12-22 19:12:43 EST · **Closed:** 2026-12-23 01:20:55 EST
**Plan:** [202612/bead\_change\_messages.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_change_messages.md)

## Description

gates: refuse close, declare, monitor and plan commands until changes are read, and stop prepared completions from skipping them.

## Notes

[2026-12-23T06:20:47Z · sase-23l.5] CONTRACT FOR LATER PHASES (src/sase/bead/changes/):
- unread.py: `unread_bead_changes(session, cwd=, refresh=)` returns the changes the store confirms are unread. It fetches when the signal names an event this clone lacks. `refresh=True` always syncs first, which also finds changes from another machine; the finishing cutoff wants that. Any tracking failure returns nothing.
- A published change that cannot be fetched is logged and does not count. No read could clear it, so holding an agent to it would leave no way to finish.
- gates.py: `refuse_unread_changes(command, closing=)` prints the refusal and the notice on stderr, marks the changes shown, and returns True. It only applies when the origin is `agent` and SASE_TOOL_RUN_ID is unset, so the commit finalizer's own `sase bead close` passes.
- render.py: `render_change_notice(bead_id, changes)` is the full notice, including the BEAD CANCELED heading. FOR sase-23l.4: use it rather than a second copy. A refusal already prints it, so print only the short line, or nothing, after one.
- session.py: `run_change_session(artifacts_dir)` names a run's session from its own metadata. Use it for host work on a run, because the process settling a monitor can belong to another agent.
- `BeadSessionRecord.read_at` gives the first read time of each event.
FOR sase-23l.7: the declaration gate does not know about the cutoff. In a finalizer-owned turn it still refuses for a change that landed after finishing started. Once the cutoff exists, limit the gate to the events in it, or a too-late change can cost the declaration.

[2026-12-23T06:20:55Z · sase-23l.5] While an agent has unread changes on its bead, `sase final submit`, `prepare` and `defer`, `sase monitor start`, `sase plan propose` and closing its own bead all refuse, print the notice and change nothing. Reading the bead clears it. `sase final context` lists what is unread and what this turn has read. A prepared completion checks after syncing the bead store and again just before the first commit; anything unread starts the follow-up agent with reason unread_bead_changes.

Beyond the plan: `sase final defer` and `sase bead update --status closed` are gated too, because either one would have been a way around the refusal. Both prepared-completion checks are skipped once a commit has landed, since a later change is too late by then.

Verified:
- 26 new tests, most of them running the real handlers across two real clones: each refusal and its clearing after a read; people, SASE itself, tool runs and other beads never refused; an unreadable store letting everything through; a change from another machine; a change landing between the two completion checks.
- On the real bead store the gate stayed quiet with nothing unread and took about 30 ms warm.
- `sase tool run check` passed (run 594887b1a62e89e0bd11f94bba28e4c3, exit 0). An earlier run stopped at symvision because sase-bob was not open in this workspace; opening it fixed that with no code change. sase-21z.2 and sase-21z.5 already note the same failure.

## Dependencies

- **Depends on:** [sase-23l.3](sase-23l.3.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [sase-23l.7](sase-23l.7.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23l.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.5/README.md) | [sase-23l.5](sase-23l.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f95441e`](https://github.com/sase-org/sase/commit/f95441ebd9ab2a9cc16765984c08679d8af8e306) | feat(bead): refuse to finish while bead changes are unread | [sase-23l.5](sase-23l.5.md) | 2026-12-23 01:22:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23l.11][1] | Need sibling phase notes and proposed follow-ups | 1 |
| read-by | [agent:sase-23l.4][2] | Conflict repair: understand phase 5 gate intent | 1 |
| read-by | [agent:sase-23l.5][3] | Seed change tracking with the new code and confirm the gate stays quiet | 4 |
| read-by | [agent:sase-23l.6][4] | Contract notes for the status phase | 2 |
| read-by | [agent:sase-23l.7][5] | Contract notes from the gates phase | 1 |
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
