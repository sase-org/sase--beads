# Bead: sase-252.1.5.1.3 — Remember which boots the service has handled

[Bead Pages](../README.md) / [sase-252.1.5.1](sase-252.1.5.1.md) / sase-252.1.5.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.5.md) · **Assignee:** `sase-252.1.5.1.3` · **Size:** medium
**Created:** 2026-12-26 17:03:56 EST · **Closed:** 2026-12-26 19:08:41 EST
**Plan:** [202612/recover\_waiting\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/recover_waiting_agents.md)

## Description

store: serialize restart updates, boot history and interrupted scans using the existing core state machine.

## Notes

[2026-12-27T00:08:00Z · sase-252.1.5.1.3] API for the later phases: sase.reboot.store.RebootStore. read() takes no lock; observe_boot() notes the running boot and opens or resumes its restart; change(restart_id, launches=...) is the one locked update, with advance(events, turns=...), save_scan_position, retire_boots, queue_notice, notice_tried and begin_restart. Pass state.ended_boot_ids to judge_after_restart. While state.unhandled_boot_ids is not empty the scan is incomplete, so protect everything. state.carried holds agents that an earlier restart still owes: reconcile a row that says starting before deciding again, and do not auto-start one that was held or needs_you. retire_boots is refused until every carried and listed agent is decided, and settled is refused until the boots are retired. Phase .4 drops the RebootStore and judge_after_restart rows from the Justfile. sase needs the sase-core commit that adds machine_restart_outstanding.

[2026-12-27T00:08:41Z · sase-252.1.5.1.3] Added src/sase/reboot (RebootStore): one private, versioned file per SASE home and host, changed under an interprocess lock and replaced atomically with fsync. It keeps the boots seen, the newest and earlier restart records, unhandled boots, scan position, exact turns with their bead and epic, carried agents of an interrupted restart, and pending notices. Added machine_restart_outstanding to sase-core with its binding and facade. Not connected to startup or any job yet; phases .4 to .7 do that. Verified: sase tool run check passed in sase (4d1e09e7aa2d30b5664469a3ab53de62) and sase-core (f59a6986822fc60517c06d6ea16c78de); 44 focused store and facade tests cover concurrent openers, service restarts in one boot, first boot, planned return, supersession, the ten-minute rule, unusable state and crashes while saving; 12 separate processes with real boot facts agreed on one state. The three Justfile rows for advance_restart, open_restart_for_boot and restart_is_active are gone; RebootStore has a row keyed to sase-252.1.5.1.4. No epic symbols are left for this phase.

## Dependencies

- **Blocks:** [sase-252.1.5.1.4](sase-252.1.5.1.4.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-252.1.5.1.7](sase-252.1.5.1.7.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.5.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.3/README.md) | [sase-252.1.5.1.3](sase-252.1.5.1.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@127297f`](https://github.com/sase-org/sase-core/commit/127297fd00fca4daa436a6480e0a0783a5baaa49) | feat(machine-restart): name the agents a record still owes | [sase-252.1.5.1.3](sase-252.1.5.1.3.md) | 2026-12-26 19:09:36 EST |
| sase | [`ca55737`](https://github.com/sase-org/sase/commit/ca557370323500996aa6233269e7d721de866249) | feat(reboot): remember which boots need a recovery | [sase-252.1.5.1.3](sase-252.1.5.1.3.md) | 2026-12-26 19:11:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.5.1.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-252.1.5.1.4][2] | Context for phase inventory | 1 |
| read-by | [agent:sase-252.1.5.1.5][3] | Need sibling phase notes for claims | 1 |
| read-by | [agent:sase-252.1.5.1.6][4] | Need sibling phase notes and handoffs for replay phase | 1 |
| read-by | [agent:sase-252.1.5.1.7][5] | Need sibling phase notes and handoffs for the service phase | 1 |
| read-by | [agent:sase-252.1.5.1.8][6] | Sibling phase notes for the exercise phase | 1 |
| read-by | [agent:sase-252.1.5.1.land][7] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.6/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.7/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.8/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md

<!-- sase:referenced-by:end -->
