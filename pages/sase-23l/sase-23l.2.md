# Bead: sase-23l.2 — Store what each agent session has seen

[Bead Pages](../README.md) / [sase-23l](README.md) / sase-23l.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23i.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23i.plan.md) · **Assignee:** `sase-23l.2` · **Size:** medium
**Created:** 2026-12-22 19:12:42 EST · **Closed:** 2026-12-22 19:49:52 EST
**Plan:** [202612/bead\_change\_messages.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_change_messages.md)

## Description

ledger: in sase-core, add the per-bead signal file and per-session record with locked, atomic updates and pruning.

## Notes

[2026-12-23T00:49:52Z · sase-23l.2] Added bead/change_ledger/ in sase-core, plus Python bindings. Verified: sase tool run check passed in sase-core (run 9ccb56e22d8901049503b1506b42036d); the 22 ledger tests also pass with TMPDIR behind a symlink. They cover two real processes writing at once, a process dying between write and rename, damaged files, any-order and repeated updates, pruning, and a standard-library Python reader finding unread events from the two files.

For wiring: bindings are bead_change_signal_publish/_read, bead_change_session_update/_read/_list, and bead_change_ledger_paths/_tracked_beads/_prune/_wire_schema_version. The module doc in bead/change_ledger/mod.rs gives the file layout and the compare rule.
- Seeding every turn is safe: the earliest baseline wins. A record with a null baseline means nothing is unread yet.
- The latest finishing cutoff wins, so save it once per finish. Use clear_cutoff when a session starts working again.
- Every write also prunes once a day, so no scheduled job is needed.
- The signal keeps the 50 events with the newest timestamps. On a bead with more than 50, an event merged in late with an old timestamp can be left out; the signal then has truncated=true and only the bead store has the full answer.

## Dependencies

- **Blocks:** [sase-23l.3](sase-23l.3.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23l.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.2/README.md) | [sase-23l.2](sase-23l.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@e42b54b`](https://github.com/sase-org/sase-core/commit/e42b54b55687319710407ff078408a6bd645be57) | feat(bead): record what each agent session has seen of a bead | [sase-23l.2](sase-23l.2.md) | 2026-12-22 19:50:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23l.11][1] | Need sibling phase notes and proposed follow-ups | 1 |
| read-by | [agent:sase-23l.2][2] | Confirm the phase closed | 2 |
| read-by | [agent:sase-23l.3][3] | Predecessor API and notes for wiring | 1 |
| read-by | [agent:sase-23l.5][4] | Need sibling phase status and notes for the gates phase | 1 |
| read-by | [agent:sase-23l.6][5] | Sibling phase status and notes for the status phase | 1 |
| read-by | [agent:sase-23l.8][6] | Sibling phase status for the hook phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.11/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.5/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.6/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.8/README.md

<!-- sase:referenced-by:end -->
