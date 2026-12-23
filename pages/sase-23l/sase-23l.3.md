# Bead: sase-23l.3 — Track changes and reads in every bead command

[Bead Pages](../README.md) / [sase-23l](README.md) / sase-23l.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23i.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23i.plan.md) · **Assignee:** `sase-23l.3` · **Size:** medium
**Created:** 2026-12-22 19:12:42 EST · **Closed:** 2026-12-22 23:59:49 EST
**Plan:** [202612/bead\_change\_messages.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_change_messages.md)

## Description

wiring: stamp origins, publish signals, seed and inherit session records, record reads, and show what changed in sase bead read.

## Notes

[2026-12-23T04:59:16Z · sase-23l.3] CONTRACT FOR LATER PHASES (src/sase/bead/changes/, core facade in src/sase/core/bead_changes_facade.py):
- origin.py: `bead_event_origin("host"|"human"|"bridge"|"agent")` is a context manager and a decorator. `bead_event_origin_env(...)` hands the scope to a child process through SASE_BEAD_EVENT_ORIGIN, which every agent launch strips. Plugins import both from `sase.bead.changes`. `resolve_bead_event_origin()` decides: scope, then inherited scope, then agent marker (a monitored command counts as agent), then human.
- session.py: `current_change_session()` returns the durable session ID plus assigned bead, or None for people, monitors and jobs. Use it rather than `AgentIdentitySnapshot.current()`, which scans every project and took over 4 s cold; this takes about 20 ms. `session_bead_changes(session, beads_dir, seen)` is the confirmed unread check against the store (about 50 ms on the real store). `record.seen` is what the session never has to read again. `start_change_session()` runs before every prompt; it seeds once and clears a finishing cutoff.
- render.py: `render_change_lines(changes)` is the shared renderer. `BeadChange.from_wire` accepts both core changes and signal events.
- A record with no baseline means nothing is unread. The next full or JSON read seeds it.
- An agent's own events are saved as `written` before anything publishes them, so a file-only comparison does not flag them. If that save failed, only `session_bead_changes` knows they are its own: confirm against the store before refusing anything.
- A change can be published but not fetchable yet (push failed, remote down). The read says so on stderr and leaves it unread.
- `BeadSessionRecord` exposes baseline, read, written and has_cutoff. Add `shown` and the cutoff IDs when you need them.
- In-tree stores publish no signals, because another clone cannot fetch an uncommitted event.

[2026-12-23T04:59:25Z · sase-23l.3] PROPOSED FOLLOW-UP: warm-up GC test keeps one DetailHeaderSummary under load — tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads fails with {"...prompt_panel._agent_display_state.DetailHeaderSummary": 1} in about 1 of 4 runs under `-n 8 --dist=each`. It fails the same way on a clean export of base 738104663e, so this phase did not cause it. The signature differs from sase-20p (Macro and InputArg), sase-1zq and sase-21j (pending tasks).

[2026-12-23T04:59:32Z · sase-23l.3] PROPOSED FOLLOW-UP: a GitHub issue closed or reopened by a person does not notify the agent on its mirrored bead — the external issue mirror is a scheduled job, so its writes carry origin `host` as the plan says. If those should reach the agent, mark that one path `bridge` in external_mirror/_issue_apply.py.

[2026-12-23T04:59:49Z · sase-23l.3] Every bead write now records its origin, writes and syncs publish signals, each agent session gets a starting point before its first prompt, and `sase bead read` shows and clears what changed. The core pin already included both core commits, so it did not move.

Verified:
- 25 tests run the real handlers across two real clones: a note from another clone is fetched and shown; an agent's own notes, returns and closes stay quiet; a note landing between render and record stays unread; finalizer notes stay quiet; a failed write, compact output or another bead clears nothing; no note text reaches the ledger or logs; broken tracking never breaks a command. More tests cover origins, rendering, the job environment and the runner hook.
- A live JSON read of this bead with the new code worked on the real store.
- `sase tool run check` (run 3174c2f6516627c9acf0e3d8a416ba03) exited 1: every lint and docs stage passed, 69219 tests passed and 2 failed. Both failures are tracked flakes. The hijack canary has the sase-1yy signature and passed 2 of 2 alone. The warm-up GC test has the sase-20p signature and passed 2 of 2 alone; under load it also fails on a clean base export.

## Dependencies

- **Depends on:** [sase-23l.1](sase-23l.1.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [sase-23l.2](sase-23l.2.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [sase-23l.4](sase-23l.4.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [sase-23l.5](sase-23l.5.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23l.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.3/README.md) | [sase-23l.3](sase-23l.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`047d726`](https://github.com/sase-org/sase/commit/047d72602f16b5003e81ca256922695ea1aec3eb) | feat(bead): track changes and reads in every bead command | [sase-23l.3](sase-23l.3.md) | 2026-12-23 00:01:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23l.1][1] | check whether the wiring phase already knows about the optional actor mismatch | 1 |
| read-by | [agent:sase-23l.11][2] | Need sibling phase notes and proposed follow-ups | 1 |
| read-by | [agent:sase-23l.2][3] | See the consumer phase's notes before finalizing the ledger API | 1 |
| read-by | [agent:sase-23l.3][4] | Need the phase scope and design file | 3 |
| read-by | [agent:sase-23l.4][5] | Need what the prior phase landed | 1 |
| read-by | [agent:sase-23l.5][6] | Need sibling phase status and notes for the gates phase | 1 |
| read-by | [agent:sase-23l.6][7] | Sibling phase status and notes for the status phase | 2 |
| read-by | [agent:sase-23l.8][8] | Sibling phase status for the hook phase | 1 |
| read-by | [agent:sase-23l.9][9] | Contract notes from wiring phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.11/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.3/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.4/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.5/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.6/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.8/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.9/README.md

<!-- sase:referenced-by:end -->
