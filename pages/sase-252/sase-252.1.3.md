# Bead: sase-252.1.3 — Never launch a paused phase twice

[Bead Pages](../README.md) / [sase-252.1](sase-252.1.md) / sase-252.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-252.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-252.plan.md) · **Assignee:** `sase-252.1.3` · **Size:** small
**Created:** 2026-12-26 11:37:10 EST · **Closed:** 2026-12-26 12:30:17 EST
**Plan:** [202612/seamless\_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)

## Description

epics: make bead work preserve a phase whose agent is held for recovery, where today it deletes that agent and launches the phase again.

## Notes

[2026-12-26T17:30:08Z · sase-252.1.3] PROPOSED FOLLOW-UP: pytest loses the tests/test_bead conftest fixtures when file arguments alternate between directories — `pytest tests/test_bead/test_epic_rearm_guard.py tests/test_agent_hijack_ledger.py tests/test_bead/test_cli_work_epic_already_running.py` ends with "fixture project_dir / fake_cli_work_macros not found" errors, while the same kind of selection in sorted order passes. Not caused by this phase; none of the three files is new.

[2026-12-26T17:30:17Z · sase-252.1.3] bead work now asks the hijack ledger before it classifies an owner. A phase, land agent, session member or assigned retry under an active hijack (requested, latched, stopping, stop_blocked, held, resolving) is PRESERVE: not deleted, not relaunched. The preview names the hold and the command that continues it. Verified: 23 new tests cover an epic with one held agent and dead waiters by hand and through the epic_rearm proc and scan, a hold continued, dismissed or started during the launch, a held land agent, and a held session member; 21 of them fail with the ledger lookup disabled. Full test lane 13103 passed, 8 skipped, and every just check stage passed (the stages after symvision were run one by one, once sase-bob was opened for its pragmas). For the pause phase: the hold wording lives in _hold_detail in src/sase/bead/cli_work_cleanup_holds.py.

## Dependencies

- **Blocks:** [sase-252.1.5](sase-252.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.3/README.md) | [sase-252.1.3](sase-252.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c2f4440`](https://github.com/sase-org/sase/commit/c2f4440d234981ed49fd14d886e1d159f2fb7dd8) | fix(bead): never launch a phase that is held for recovery twice | [sase-252.1.3](sase-252.1.3.md) | 2026-12-26 12:31:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--2][1] | Size up the reboot phases for the release question | 3 |
| read-by | [agent:sase-252.1.3][2] | Check for changes before closing | 2 |
| read-by | [agent:sase-252.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md

<!-- sase:referenced-by:end -->
