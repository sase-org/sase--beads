# Bead: sase-2ax.1.2 — Save how each agent ended on its run

[Bead Pages](../README.md) / [sase-2ax.1](sase-2ax.1.md) / sase-2ax.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2ax.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2ax.plan.md) · **Assignee:** `sase-2ax.1.2` · **Size:** medium
**Created:** 2027-01-01 15:06:19 EST · **Closed:** 2027-01-01 19:12:17 EST
**Plan:** [202701/standing\_run\_log.md](https://github.com/sase-org/sase--plans/blob/main/202701/standing_run_log.md)

## Description

endings: save every run agent's ending as a contribution when it ends, keep a small marker when an agent is dismissed, and judge runs from what was saved.

## Notes

[2027-01-02T00:11:54Z · sase-2ax.1.2] API for the next phases:
- sase.axe.standing_endings: unsaved_endings(project, bead) and record_endings(...) build one BeadContribution per ended agent of a run. _outcome there is the place for causes. is_standing_run(beads_dir, bead) covers run beads and reviewed beads.
- sase.axe.standing_agents: look_at_agents(...).agents has one RunAgent per agent, with turns, tries, working, outcome and end.
- An agent that vanished is saved as failed WITHOUT finished_at. saved_end() reads that as interrupted, which keeps its free retry. The causes phase can use cause=vanished instead.
- An agent whose done.json was deleted before this change (stopped_at set, no marker) gets no contribution, because its files cannot tell how it ended. sase-29x, sase-2a9 and sase-2al are such runs; sase-29r and sase-29s also give nothing. The backfill needs the dismissed bundle for them.
- Dismissing leaves run_ending.json (sase.agent.ending_marker) with outcome, finished_at and retried_as_timestamp.
- New sase imports inside standing_* functions must go into STANDING_PRELOAD_MODULES.
- On a run bead the agents show up under FOLLOWERS until the cli phase replaces that with AGENTS.

[2027-01-02T00:12:01Z · sase-2ax.1.2] PROPOSED FOLLOW-UP: The TUI import budget test is red on the clean base (2d92de7087: 11,368,876 bytes against the 11,366,949 cap), tracked by sase-29j. This phase adds 50 bytes, the marker hook in agent_cleanup_execution.

[2027-01-02T00:12:17Z · sase-2ax.1.2] Every ended agent of a run is saved as a contribution by the worker, every tick and the settlement. Dismissing leaves run_ending.json, and runs are judged from done.json, then the marker, then the contribution. Owners are left out of FOLLOWERS. sase-bob's followers_of no longer fails when only the owner was saved. Verified: 26 new endings tests plus an owner test; sase tool run check in sase gave 76365 passed with only the known import budget failure (sase-29j); in sase-bob 5079 passed, and the 113 tests that failed or errored there for lack of the research plugin in the venv pass with it installed; on the real store the collector returned the right agent, times and commit for sase-2ar, sase-2au, sase-2aw, sase-2b4, bob-cli-1bj and bob-cli-1bs, in about 0.2 s per run.

## Dependencies

- **Depends on:** [sase-2ax.1.1](sase-2ax.1.1.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [sase-2ax.1.3](sase-2ax.1.3.md) ✓ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-2ax.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.1.2/README.md) | [sase-2ax.1.2](sase-2ax.1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`b941cbe`](https://github.com/sase-org/sase/commit/b941cbebc31944e84c723b38c4fea5968d6d1c87) | feat(axe): save how each agent of a standing run ended | [sase-2ax.1.2](sase-2ax.1.2.md) | 2027-01-01 19:14:11 EST |
| sase-bob | [`sase-bob@64cb95a`](https://github.com/bobs-org/sase-bob/commit/64cb95af234cc36174e945f244191d99d3ed27be) | fix(sase-api): accept a bead on which only the owner's work is saved | [sase-2ax.1.2](sase-2ax.1.2.md) | 2027-01-01 19:15:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-2ax.1.2][1] | Check for changes before closing | 2 |
| read-by | [agent:sase-2ax.1.3][2] | Need what the previous phase landed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.1.3/README.md

<!-- sase:referenced-by:end -->
