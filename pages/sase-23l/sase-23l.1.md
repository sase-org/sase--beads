# Bead: sase-23l.1 — Record who made each change and work out what is unread

[Bead Pages](../README.md) / [sase-23l](README.md) / sase-23l.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23i.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23i.plan.md) · **Assignee:** `sase-23l.1` · **Size:** medium
**Created:** 2026-12-22 19:12:41 EST · **Closed:** 2026-12-22 21:47:49 EST
**Plan:** [202612/bead\_change\_messages.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_change_messages.md)

## Description

events: in sase-core, add an optional origin to bead events and return the unread, must-read changes for a set of seen event IDs.

## Notes

[2026-12-23T02:47:33Z · sase-23l.1] CONTRACT FOR WIRING (sase-core): every mutating bead binding, including bead_cli_execute, takes an optional trailing origin= (human|agent|bridge|host; anything else raises ValueError). Query: bead_unread_changes(beads_dir, bead_id, seen_ids, session_members, other_agents) with session_members in the bead_touch_member_query dict shape. It returns event_ids (every event on the bead) and changes. (1) Save all event_ids as seen, not only the unread ones: a merge can turn an event that changed nothing into one that did. event_ids also answers "does this clone have event X yet". (2) issue_updated events used to record the bead CREATOR as actor, so own-edit matching could not work. bead_update and bead_update_many now accept fields["actor"]; pass the acting agent there whenever you pass origin="agent". With an origin and no actor the store owner is recorded, as close and open do. (3) Events from before origins that carry only the creator come back with no actor and never count as the session own.

[2026-12-23T02:47:41Z · sase-23l.1] PROPOSED FOLLOW-UP: none new from checks — tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails in the sase check with 11,904,411 bytes vs the 11,896,376 cap; sase-23j.1 already records the identical number on a clean export of base 448bf2ebc8, and this phase changes no file under src/.

[2026-12-23T02:47:49Z · sase-23l.1] Added an optional origin to bead events, stamped in MutationView::stage_event and left out of event IDs, plus bead/changes/ with bead_unread_changes. Verified: full sase-core check passes (sase tool run check, exit 0). Tests cover each table row through real mutations, a bead closed by its own agent, a late merge with an old timestamp, events with no origin, and stamping on both the cached and replay paths. A new sase test merges events carrying origin through the then-installed core that did not know the field and keeps them byte for byte. On the real bead store event_ids match bead_history and unread checks took 50-80 ms. sase check ran against the new core: 69165 passed, 4 failed; 3 passed when rerun alone (load flakes), and the TUI import budget failure is pre-existing and tracked on sase-23j.1.

[2026-12-23T03:20:01Z · sase-23l.1] PROPOSED FOLLOW-UP (for the wiring in sase-23l.3): bead_unread_changes and bead_change_signal_publish disagree on `actor`. The query leaves the key out when an event from before origins names only the bead's creator (BeadChangeWire.actor is optional), but the ledger requires it (BeadChangeSignalEventWire.actor is a plain String with no default). Passing `changes` straight to publish raises ValueError and rejects the whole batch. Either pass actor="" for those events (the ledger accepts an empty actor) or make the ledger field default to empty in sase-core. Found by reading both modules while rebasing this phase onto sase-23l.2 (landed as sase-core 05b7918b); no test covers the pair together.

## Dependencies

- **Blocks:** [sase-23l.3](sase-23l.3.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23l.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.1/README.md) | [sase-23l.1](sase-23l.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@05b7918`](https://github.com/sase-org/sase-core/commit/05b7918b79d280659bdce688f734196a29b5fb9f) | feat(bead): record who made each change and report what is unread | [sase-23l.1](sase-23l.1.md) | 2026-12-22 22:07:38 EST |
| sase | [`7381046`](https://github.com/sase-org/sase/commit/738104663e4055d4c69743cf59bf08ea6aa64ee1) | test(bead): keep event fields an older sase does not know | [sase-23l.1](sase-23l.1.md) | 2026-12-22 22:22:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23l.1][1] | decide bead_action and check whether phase 1 is complete before final declaration | 2 |
| read-by | [agent:sase-23l.11][2] | Need sibling phase notes and proposed follow-ups | 1 |
| read-by | [agent:sase-23l.2][3] | Preceding phase interface | 3 |
| read-by | [agent:sase-23l.3][4] | Predecessor API and notes for wiring | 1 |
| read-by | [agent:sase-23l.5][5] | Need sibling phase status and notes for the gates phase | 1 |
| read-by | [agent:sase-23l.6][6] | Sibling phase status and notes for the status phase | 1 |
| read-by | [agent:sase-23l.8][7] | Sibling phase status for the hook phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.11/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.3/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.5/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.6/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.8/README.md

<!-- sase:referenced-by:end -->
