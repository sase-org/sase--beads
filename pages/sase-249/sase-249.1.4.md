# Bead: sase-249.1.4 — Connect every way to cancel a bead

[Bead Pages](../README.md) / [sase-249.1](sase-249.1.md) / sase-249.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-249.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-249.plan.md) · **Assignee:** `sase-249.1.4` · **Size:** medium
**Created:** 2026-12-23 19:14:02 EST · **Closed:** 2026-12-24 15:58:43 EST
**Plan:** [202612/canceled\_bead\_stops\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/canceled_bead_stops_agents.md)

## Description

wire: call the engine from the CLI and the TUI, add the 10-second job, the replies, --keep-agents, notifications and docs, then turn the rule on.

## Notes

[2026-12-24T20:58:07Z · sase-249.1.4] PROPOSED FOLLOW-UP: a bead close that fails in the TUI says nothing — `_submit_bead_close` in src/sase/ace/tui/actions/_artifacts_beads_mutations.py ignores a failed completion, and session workers show no toast of their own. Closing a bead with open descendants and without the force box, for example, closes the dialog and changes nothing. It was like this before this phase; the other bead mutations in _artifacts_beads_common.py ignore failures the same way.

[2026-12-24T20:58:14Z · sase-249.1.4] PROPOSED FOLLOW-UP: three tests in tests/core/test_disk_footprint_inventory.py still fail on athena with XDG_CACHE_HOME set, as on the clean base (already tracked by sase-22r). All 15 pass with it unset.

[2026-12-24T20:58:43Z · sase-249.1.4] Canceling a bead now stops its agents, and `bead.cancel.stops_agents` is on by default.

**What it does**
- `sase bead close -R canceled` and the TUI's close dialog stop the agents once the close is saved, wait up to 15 s and say what happened. `-k/--keep-agents`, and the same choice in the dialog, spare them. The dialog shows how many agents would stop.
- The new job `bead_cancel_checks` (waits routine, same trigger as `bead_claim_checks`, 60 s quiet limit) finishes the rest: crashes, gate closes, cancels from other machines, and agents that started in spite of a cancel. Its first pass only notes where each store stands. An idle pass takes 0.12 s on athena and reads no store.
- A person hears once of an agent that has not stopped after a minute, and once of work that was lost. A workspace that is kept because saving failed already has its own notice from workspace retention.
- Docs, the decision record `canceled-bead-stops-agents` and the bullet in sase_beads.md are in. That note is generated, so the bullet is in its template.

**Different from the plan**
- `sase bead update` makes no call. It cannot record a cancel: `--status closed` always closes as done.
- Fixed in the engine: canceling an old bead on athena read 5,000 abandoned turns, hit the cap and could never report an all-clear. Turns that name neither the bead nor its clan are now left out (9 s down to 2 s, no gap).

**For bob (sase-249.1.5)**
- The contract in note 1 on sase-249.1.3 still holds. A close under `bead_event_origin("bridge")` counts as a person's. The job also picks it up, so a bridge that dies after the close leaves no agent running.
- `preview_bead_agents(project, bead_ids)` in `sase.agent.bead_stop` says whom a cancel would stop.

**For landing**
- The setting takes effect with the next `sase` update on each machine. Runners started before 6dc3dd8bca lack the finish record, so let them end first.
- Not tried with a real model or across two real machines.

**Verified**
- Five end-to-end tests with real runners, processes, stores and `sase` commands, where only the model is scripted: a working agent is stopped and its snapshot restores, a monitor gets no follow-up, a finishing agent finishes, `-k` holds against the job, and the job stops an agent whose close command died. They passed in three runs in a row.
- Every stage of the check recipe, run as parallel parts, so there is no single check run to look up. All 21 lint, docs and validation stages pass. The full suite ran as four shards: 70,676 passed, 5 failed. Two of those were mine: a pinned count, fixed and passing, and the memory drift test, which needs the new record to be tracked by git and passes once it is. The other three are the disk footprint tests of sase-22r.
- Three new goldens of the close dialog, looked at one by one.

## Dependencies

- **Depends on:** [sase-249.1.3](sase-249.1.3.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [sase-249.1.5](sase-249.1.5.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-249.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.4/README.md) | [sase-249.1.4](sase-249.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a729927`](https://github.com/sase-org/sase/commit/a7299270ba0ac3fb4d4a2f2f742d254b21ddc8a5) | feat(bead): stop a bead's agents when a person cancels it | [sase-249.1.4](sase-249.1.4.md) | 2026-12-24 16:00:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-249.1.4][1] | Check for changes before closing | 2 |
| read-by | [agent:sase-249.1.5][2] | See what the previous phase delivered | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.5/README.md

<!-- sase:referenced-by:end -->
