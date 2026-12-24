# Bead: sase-249.1.3.1.2 — Keep the workspace safe until every changed checkout is saved

[Bead Pages](../README.md) / [sase-249.1.3.1](sase-249.1.3.1.md) / sase-249.1.3.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-249.1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-249.1.3.md) · **Assignee:** `sase-249.1.3.1.2` · **Size:** medium
**Created:** 2026-12-24 03:56:24 EST · **Closed:** 2026-12-24 08:11:13 EST
**Plan:** [202612/stop\_canceled\_bead\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/stop_canceled_bead_agents.md)

## Description

preserve: protect the exact owner against early release, reuse and verify recovery snapshots across all opened repositories, and make interrupted cleanup resumable. Test capture failures and changed ownership.

## Notes

[2026-12-24T12:33:54Z · sase-249.1.3.1.2] CONTRACT FOR LATER PHASES (runners, members, reconcile): how to save a turn's work

`sase.agent.bead_stop` now exports four steps, all returning `SaveResult`:
1. `prepare_save(target)` holds the workspace and saves what is in it. Signal only if the result is `ok`. It is ok even when some work could not be saved (`errors`), because the workspace is then kept.
2. `recheck_target(target)`. If it may no longer be stopped, call `undo_save(identity)`. When that is not ok, the turn ended first, so call `finish_save` once it is dead.
3. Stop it and verify that it is dead.
4. `finish_save(identity)` saves the last changes and releases exactly the claim that was held, or keeps the workspace if something could not be saved. It checks for itself that nothing still runs; if something does it changes nothing and returns `ok=False` with `survivor_pids`. Stop those and call it again.
`repair_saves(project)` finishes every interrupted save. It goes by the held claims, so it also finds turns whose bead was reopened. Call it at the start of a pass.

`ok=False` always means: nothing was lost, repeat the step later. Every step can be repeated after a crash. `identity` is `target.turn.identity`.

For members: `cancel_gate_turn` and `stop_exact_monitor` can be called between prepare and finish as they are. Their settlement leaves a held claim alone. For a pending gate, finish_save waits until the gate is settled. A waiting runner is not finished while `waiting.json` exists, so remove it first.

For runners: `surviving_agent_processes(pid, artifacts_dir=...)` in `sase.agent.user_kill` lists what `terminate_agent_processes` would still stop, without signalling. A runner that ends while held leaves its claim to finish_save, whether it was signalled or finished by itself.

What the report shows: `saved` (the snapshot's manifest file, for `restore_git_snapshot`), `save_errors`, and `retained_workspace`. An interrupted save shows as state `cleanup`.

Known limits:
- A turn without a workspace claim (home, or already released) is neither held nor saved. Nothing gives its files away.
- A turn in state `cleanup` without `saved_work` was not stopped by us. `finish_save` does nothing for it; the stale sweep or its own settlement cleans it up.
- If a claim moves to a successor while it is held (only possible after a reopen), the temporary pin moves along. The successor's own release removes it.
- Commits that were made but not pushed are not part of a snapshot when the checkout is otherwise clean. The next launch in that workspace protects them, as after any kill.

[2026-12-24T12:34:03Z · sase-249.1.3.1.2] PROPOSED FOLLOW-UP: gate settlement misses the repositories of a gate whose creator started on another day — `_gate_evidence_artifacts_dir` (src/sase/gate_turn/start_claim.py) looks for the creator under the day directory of the gate, but turns are stored by their own day. 13 of 210 gates of sase in 202612 have such a parent, for example 20261217010302 with parent 20261216105040. The baseline and opened repositories are then not found, so only the main checkout is checked for unsaved work before the workspace is released. `resolve_agent_artifact_timestamp_path` finds the right directory. Exists on the base 3bce24cead; the new save code does not use the broken lookup.

[2026-12-24T12:34:09Z · sase-249.1.3.1.2] PROPOSED FOLLOW-UP: a monitor settlement that dies while it looks again at a workspace it already kept leaves `diagnostics/pending_workspace_retention.json` behind, and nothing removes it — 7 of the claims of sase on athena are in that state (#12, #14, #16, #22, #26, #31, #34; the pending files date from 2026-11-14 to 2026-12-19). `pending_retention_retains_claim` honors such a file without a time limit, so workspace.held_claim_ttl_days (default 14) cannot free those workspaces; six of the seven are older than 14 days. The report for canceled beads no longer calls these unfinished, but the workspaces stay taken.

[2026-12-24T12:34:16Z · sase-249.1.3.1.2] PROPOSED FOLLOW-UP: `sase tool run check` still cannot go green on athena — the same three tests in tests/core/test_disk_footprint_inventory.py fail on the clean base 3bce24cead (already tracked by sase-22r; triage names sase-21i).

[2026-12-24T12:34:23Z · sase-249.1.3.1.2] PROPOSED FOLLOW-UP: `just check` fails at lint (symvision) in a workspace where nobody opened sase-bob — five pragmas in src/sase/agent/bead_binding.py and src/sase/bead/approved_launch.py are then reported as "does not reference symbol". The recipe passes --external-repo-path sase/repos/linked/sase-bob without checking that it exists. `sase repo open sase-bob` fixes it for that workspace.

[2026-12-24T12:35:01Z · sase-249.1.3.1.2] VERIFIED (closing note; the host closes this bead with the commit, because the close guard still sees the two --epic-symbol rows upstream until the commit that removes them lands): built prepare_save, finish_save, undo_save and repair_saves in sase.agent.bead_stop, plus a hold on the exact workspace claim that the runner's signal handler and shutdown, the VCS release step, gate and monitor settlement and the stale sweep all respect. 87 new save tests with real Git repositories, claim files and processes cover staged, unstaged and untracked work, the last write before death, failed captures, a replaced owner, a surviving child, an earlier pin, and a crash after each step that is then repeated, undone or repaired. Removing 16 safeguards one at a time made at least one test fail each time. Final sase tool run check: every lint stage passed, 70322 tests passed, 3 disk-footprint tests failed as they do on the clean base (sase-22r).

[2026-12-24T13:11:13Z · sase-249.1.3.1.2] Closed by explicit `sase stitch create -B close` after create_commit landed a1c6dd9a2e ("feat(bead): save a stopped agent's work before its workspace is reused"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-249.1.3.1.2` if more work remains.

## Dependencies

- **Depends on:** [sase-249.1.3.1.1](sase-249.1.3.1.1.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [sase-249.1.3.1.4](sase-249.1.3.1.4.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [sase-249.1.3.1.5](sase-249.1.3.1.5.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [sase-249.1.3.1.6](sase-249.1.3.1.6.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-249.1.3.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.2/README.md) | [sase-249.1.3.1.2](sase-249.1.3.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a1c6dd9`](https://github.com/sase-org/sase/commit/a1c6dd9a2e3e22aa9ca687906654280b45487c47) | feat(bead): save a stopped agent's work before its workspace is reused | [sase-249.1.3.1.2](sase-249.1.3.1.2.md) | 2026-12-24 08:10:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-249.1.3.1.2][1] | Resolving the rebase conflict of this phase commit | 3 |
| read-by | [agent:sase-249.1.3.1.4][2] | Closing note of the preserve phase | 2 |
| read-by | [agent:sase-249.1.3.1.5][3] | Need epic decisions and sibling phase results for the members phase | 1 |
| read-by | [agent:sase-249.1.3.1.6][4] | Need sibling phase result for reconcile | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.6/README.md

<!-- sase:referenced-by:end -->
