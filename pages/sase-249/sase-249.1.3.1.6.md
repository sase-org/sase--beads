# Bead: sase-249.1.3.1.6 — Repeat the stop safely and clean up late child epics

[Bead Pages](../README.md) / [sase-249.1.3.1](sase-249.1.3.1.md) / sase-249.1.3.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-249.1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-249.1.3.md) · **Assignee:** `sase-249.1.3.1.6` · **Size:** medium
**Created:** 2026-12-24 03:56:25 EST · **Closed:** 2026-12-24 13:05:26 EST
**Plan:** [202612/stop\_canceled\_bead\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/stop_canceled_bead_agents.md)

## Description

reconcile: assemble the public stop and inspection APIs, serialize overlapping passes, repair late child epics, and test retries, concurrency, reopening and an eight-member swarm. Publish the API contract for wire and bob.

## Notes

[2026-12-24T17:24:35Z · sase-249.1.3.1.6] CONTRACT FOR wire AND bob: how to stop the agents of a canceled bead

`from sase.agent.bead_stop import inspect_bead_agents, stop_bead_agents`
- `inspect_bead_agents(project, bead_ids, *, beads_dir=None)` only looks.
- `stop_bead_agents(project, bead_ids, *, deadline=None, max_workers=8, beads_dir=None)` stops, looks again and returns the same report.
`project` is the project's directory name, `bead_ids` are full IDs, and everything below them is covered. `beads_dir` is the store the caller just wrote. `deadline` is a `time.monotonic()` value.

    report = stop_bead_agents(project, [bead_id], deadline=time.monotonic() + 15)
    if report.disabled: ...        # bead.cancel.stops_agents is off, nothing was looked at
    elif report.remaining: ...     # call it again later
    else: ...                      # all clear

Report (`BeadAgentsReport`), besides the fields in the note on sase-249.1.3.1.1:
- `stopped`, `left_to_finish`, `still_running`, `left_alone`: agents by outcome. Each has `reason`, `survivor_pids`, `saved` (repo and snapshot), `save_errors`, `retained_workspace` and `commits`.
- `newly_stopped`: keys of the agents that were stopped while this call ran. Use it for "7 stopped"; a repeated call does not count them again.
- `late_beads`: open beads that were created below the canceled one afterwards. `waits_for` says why one is not closed yet. They count as remaining.
- `closed_beads`: what this call closed (canceled, origin `host`).
- `cut_short`: why this call stopped early ("the time ran out", "another call is stopping them", ...). `remaining` without it means that something has to finish by itself or needs a later call.
- `commits`: also fills in later, once an agent that was left to finish has landed.

What a caller can rely on
- Any call may be killed, repeated, run beside another one or find the bead open again. No state is kept besides the bead and the turns' own records.
- Calls for a bead and anything below it exclude each other; a call waits 10 s for another one and then only reports. Beads side by side do not block each other.
- It never waits for an agent that finishes, and tries again within one call only after another agent was settled.
- After a reopen it stops nobody else, still finishes saving the work of whoever was stopped, and takes a leftover hold off an agent that goes on.
- A late epic is closed only once its agents are over, nothing is unreadable and no epic is being created. It stays open if a person carried on with it: an agent that knew of the cancel created it or works in it, or it was hijacked.

For wire
- Call it even if the bead was reopened, or a workspace that an interrupted stop holds stays taken until the next call for that project. With the setting off it does nothing at all, so that workspace then waits too.
- After a late epic was closed, the report stays `remaining` until the readable bead store has synced. A later call then finds nothing left.
- Closing late beads needs 20 s before the deadline, otherwise it is left to a later call. Use a call without a deadline in the scheduled job.
- The deadline does not cover the last look. On athena one look took 1 to 6 s, nearly all of it reading the bead store.
- An open bead that a person creates by hand below a canceled bead, with no agent, is closed too. No open bead of sase on athena is in that position today (889 checked).

Known limits
- A bead store inside the project's own repository: the close is not published from the leased checkout, so a late epic there stays `remaining`.
- A close that was committed but not published when a call died is published by the next one even if the bead was reopened in between. The late epic then has to be reopened by hand.

[2026-12-24T18:02:38Z · sase-249.1.3.1.6] PROPOSED FOLLOW-UP: this epic pushed master over the TUI import budget. tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails every time on the clean base 6dc3dd8bca (sase-249.1.3.1.4): 11,369,756 bytes against the cap of 11,366,949. It passes on 33a76fdca9, fca90e5a91 and a1c6dd9a2e. sase-1ai is about CPU time and is another problem. This phase adds nothing (same byte count as the base). `tools/tui_import_closure --diff 33a76fdca9` names the growth: sase.turns.finish_boundary +1,738, sase.agent._user_kill_intent +1,571, _user_kill_tree +375, _user_kill_request +231. Suggested fix, without raising the cap: import begin_finish and TurnStoppedError inside the functions of llm_provider/_invoke.py and _invoke_errors.py that use them, and move the bead-cancel half of _user_kill_intent into a module of its own that is loaded on use. The first part alone is 1,069 bytes short.

[2026-12-24T18:02:48Z · sase-249.1.3.1.6] PROPOSED FOLLOW-UP: `sase tool run check` still cannot go green on athena — the same three tests in tests/core/test_disk_footprint_inventory.py fail on the clean base 6dc3dd8bca (already tracked by sase-22r; triage calls them NEW and names sase-21i).

[2026-12-24T18:03:07Z · sase-249.1.3.1.6] VERIFIED (closing note; the host closes this bead with the commit, because the close guard still sees the --epic-symbol row upstream until the commit that removes it lands): Built stop_bead_agents in sase.agent.bead_stop: one call that stops everybody behind a canceled bead side by side, looks again, closes epics that were created below it too late, and reports what is left (see the contract note). It can be killed, repeated, run beside another call or find the bead reopened, and returns on time even if one stop hangs. inspect_bead_agents now lists late epics as remaining. A hold that a dead call left on an agent that may go on is taken back. bead.cancel.stops_agents stays off, and nothing calls stop_bead_agents yet.

Verified: 83 new tests with real core verdicts, processes, Git repositories, claims and a bead store in two clones with a remote. They cover an eight-member swarm where seven stop and the eighth lands its commit, a nested epic with waiting agents and queued launches, a late epic with and without agents, two calls at once, a reopen between two agents, a hanging stop, and a crash after 15 steps of a stop and 4 of a close, each made up for by the next call. Breaking 26 safeguards one at a time made a test fail each time. A read-only look at a scratch copy of the real bead store with sase-249 canceled found its 19 turns and 8 commits without a gap. Final sase tool run check: every lint stage passed, 70588 tests passed, 4 failed. All 4 fail the same way on the clean base 6dc3dd8bca: three disk-footprint tests (sase-22r) and the TUI import budget, which sase-249.1.3.1.4 exceeded (see the follow-up note). Not tried with a live agent, because the setting is off.

[2026-12-24T18:05:26Z · sase-249.1.3.1.6] Closed by explicit `sase stitch create -B close` after create_commit landed 7ea9854cdf ("feat(bead): stop everybody behind a canceled bead in one repeatable call"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-249.1.3.1.6` if more work remains.

## Dependencies

- **Depends on:** [sase-249.1.3.1.1](sase-249.1.3.1.1.md) ✓ · ⧖ 2026-12-24
- **Depends on:** [sase-249.1.3.1.2](sase-249.1.3.1.2.md) ✓ · ⧖ 2026-12-24
- **Depends on:** [sase-249.1.3.1.3](sase-249.1.3.1.3.md) ✓ · ⧖ 2026-12-24
- **Depends on:** [sase-249.1.3.1.4](sase-249.1.3.1.4.md) ✓ · ⧖ 2026-12-24
- **Depends on:** [sase-249.1.3.1.5](sase-249.1.3.1.5.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-249.1.3.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.6/README.md) | [sase-249.1.3.1.6](sase-249.1.3.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7ea9854`](https://github.com/sase-org/sase/commit/7ea9854cdf4aa37fe975af61accefba1e1337806) | feat(bead): stop everybody behind a canceled bead in one repeatable call | [sase-249.1.3.1.6](sase-249.1.3.1.6.md) | 2026-12-24 13:04:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--g][1] | Find an owner for the TUI startup size regression in sase-23j #125 | 1 |
| read-by | [agent:sase-249.1.3.1.5][2] | Need epic decisions and sibling phase results for the members phase | 1 |
| read-by | [agent:sase-249.1.3.1.6][3] | Check for changes before closing | 2 |
| read-by | [agent:sase-249.1.4][4] | Need notes that govern the wire phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.4/README.md

<!-- sase:referenced-by:end -->
