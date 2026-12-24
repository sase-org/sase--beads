# Bead: sase-249.1.3.1.1 — Find exact turns and explain what remains

[Bead Pages](../README.md) / [sase-249.1.3.1](sase-249.1.3.1.md) / sase-249.1.3.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-249.1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-249.1.3.md) · **Assignee:** `sase-249.1.3.1.1` · **Size:** medium
**Created:** 2026-12-24 03:56:23 EST · **Closed:** 2026-12-24 06:00:13 EST
**Plan:** [202612/stop\_canceled\_bead\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/stop_canceled_bead_agents.md)

## Description

targets: define the typed result, gather project and descendant turn identities, and share a bounded read-only inspection and fresh per-target Rust verdict with all stop paths. Test coverage and incomplete scans.

## Notes

[2026-12-24T10:59:35Z · sase-249.1.3.1.1] CONTRACT FOR LATER PHASES (preserve, queue, runners, members, reconcile):

Package `sase.agent.bead_stop`:
- `inspect_bead_agents(project, bead_ids, *, beads_dir=None)` returns a `BeadAgentsReport`. It takes full bead IDs and the project's directory name, covers every bead below them, and only reads. `beads_dir` is the store the caller just wrote.
- `find_targets(...)` returns `.targets`, `.elsewhere` and `.gaps`. Each target has `.turn` (`TurnFacts`, with the exact `.identity`: directory, timestamp, PID, process identity, claim tuple, gate or monitor ID) and `.verdict`.
- `recheck_target(target)` returns `.status`: `current` (fresh `.target` and core verdict), `replaced` (look for turns again) or `unknown` (do nothing). Call it right before each effect. Only a `stop` verdict on a `current` target allows a signal.
- `stop_bead_agents` is not built. Its agreed signature is in the package docstring; `reconcile` assembles it.

Report (`report.py`): each `BeadAgent` has a stable `key` (a turn's artifacts directory), `state`, `outcome` (`running`, `stopped`, `finishing`, `left_alone`, `ended`), beads, close event, reason, `survivor_pids`, `saved`, `save_errors`, `retained_workspace` and `commits`. `remaining` is False only after a complete look that found nothing. A disabled report also has `remaining=True`, so check `disabled` first. Agents of other machines are listed in `elsewhere` and do not count as remaining.

What each phase has to fill in:
- preserve: `saved` and `save_errors`. An owner with matching pending-retention evidence already shows as `cleanup`; a pinned claim or an unresolved retention record shows as `retained_workspace`.
- queue: queued launches are NOT looked at yet, so today's all-clear says nothing about them. Add them as `BeadAgent` entries with state `launch`.
- runners and members: a turn counts as `stopped` when its `stop_reason`, or `gate_`/`monitor_followup_canceled_reason`, contains "bead <id> was canceled" (`bead_cancel.names_canceled_bead`). Any other ending shows as `ended`.
- members: an epic launch monitor and an answered gate already show as `finishing`. The leased proc fallback of an epic launch is not detected.

How turns are found: every turn directory of the project is listed, and the artifact index only rules turns out, so a missing or stale index costs reads and never hides a turn. Turns that name no launch bead are read if their metadata was written after the bead was created, less one day.

Known limit: a settled turn that has only a `bead_id` and ended more than a day before the cancel is not read, so its commits are not listed.

[2026-12-24T10:59:46Z · sase-249.1.3.1.1] PROPOSED FOLLOW-UP: `sase tool run check` labeled a failure this phase caused as KNOWN — tests/test_agent_artifact_marker_path_passing_audit.py::test_tracked_marker_path_passing_sites_are_reviewed failed because of new code here (run 7fddb584939a4abf4ea36268b0fb2544, witness 0831b507b3bddab462424ad41102830a, "no owner") and passes on the clean base f13ceb0560. A test that compares a whole set fails for a different reason in each tree, so another run's failure is no witness for it, and the run ended with "no_new_failures".

[2026-12-24T11:00:04Z · sase-249.1.3.1.1] PROPOSED FOLLOW-UP: `sase tool run check` still cannot go green on athena — three tests in tests/core/test_disk_footprint_inventory.py fail the same way on the clean base f13ceb0560 (already tracked by sase-22r; triage names sase-21i).

[2026-12-24T11:00:13Z · sase-249.1.3.1.1] Built sase.agent.bead_stop: the typed report, exact-turn discovery for the canceled beads and everything below them, a fresh per-target core verdict, and the read-only inspect_bead_agents. stop_bead_agents and queued launches are left to later phases (see the contract note). Verified with real core bindings: 60 new tests cover direct, descendant, late and older turns, a settled clan member, another generation, two projects with one bead ID, reused names, a missing, empty, stale or broken index, unreadable state, the disabled setting, and that looking sends no signal and changes no file. Also canceled sase-249 in a scratch copy of the bead store and found its 19 real turns and 3 landed commits. Final sase tool run check: every lint stage passed, 70230 tests passed, and 3 disk-footprint tests failed, which fail the same way on the clean base (sase-22r).

## Dependencies

- **Blocks:** [sase-249.1.3.1.2](sase-249.1.3.1.2.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [sase-249.1.3.1.3](sase-249.1.3.1.3.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [sase-249.1.3.1.4](sase-249.1.3.1.4.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [sase-249.1.3.1.5](sase-249.1.3.1.5.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [sase-249.1.3.1.6](sase-249.1.3.1.6.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-249.1.3.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.1/README.md) | [sase-249.1.3.1.1](sase-249.1.3.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3bce24c`](https://github.com/sase-org/sase/commit/3bce24ceada4e78d50c8611042c388145041cf0c) | feat(bead): find the exact agents behind a canceled bead | [sase-249.1.3.1.1](sase-249.1.3.1.1.md) | 2026-12-24 06:02:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-249.1.3.1.1][1] | Correct the test count in my own close note | 2 |
| read-by | [agent:sase-249.1.3.1.2][2] | Need notes from dependency phase | 1 |
| read-by | [agent:sase-249.1.3.1.3][3] | See what the finished dependency phase delivered | 1 |
| read-by | [agent:sase-249.1.3.1.4][4] | Notes of finished sibling phases | 1 |
| read-by | [agent:sase-249.1.3.1.5][5] | Need epic decisions and sibling phase results for the members phase | 1 |
| read-by | [agent:sase-249.1.3.1.6][6] | Need sibling phase result for reconcile | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.4/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.5/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.6/README.md

<!-- sase:referenced-by:end -->
