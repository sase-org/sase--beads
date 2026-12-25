# Bead: sase-249.1.5 — Cancel the bead when its Obsidian task is canceled

[Bead Pages](../README.md) / [sase-249.1](sase-249.1.md) / sase-249.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-249.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-249.plan.md) · **Assignee:** `sase-249.1.5` · **Size:** medium
**Created:** 2026-12-23 19:14:02 EST · **Closed:** 2026-12-24 17:36:28 EST
**Plan:** [202612/canceled\_bead\_stops\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/canceled_bead_stops_agents.md)

## Description

bob: in sase-bob, close the bead once a canceled task stays canceled across a vault sync, and mark the agent note Dropped only when no agent is left.

## Notes

[2026-12-24T22:36:05Z · sase-249.1.5] PROPOSED FOLLOW-UP: sase-bob: tests/test_macro_workflow.py reads the host config — six tests there fail with already_bound on any machine whose own SASE config turns bob_sase.enforcement on, because the steps run in a child process that loads ~/.config/sase. They pass in CI and with an empty HOME. The executor fixture should point HOME and XDG_CONFIG_HOME at a temp folder. Reproduced on clean base 5c82fc9 and on 7fe7966.

[2026-12-24T22:36:12Z · sase-249.1.5] PROPOSED FOLLOW-UP: sase-bob: base failures seen again, all tracked already — the seven test_reactions.py redo tests (sase-22t, sase-22k) still fail on clean base 5c82fc9 and in CI run 51662985039. The research tests of test_harvest.py and test_draft.py (77 failures there, sase-20u) fail in CI only because sase-research-artifacts is not installed: with it installed next to sase they all pass, so adding it to the CI job would turn them green.

[2026-12-24T22:36:28Z · sase-249.1.5] sase-bob: a canceled Bob task now cancels its bead and stops its agents. A new first tick stage (cancel.py) waits until the task still reads [-] after a vault sync that began 60 s after the first sighting, closes the bead canceled with bridge origin and the fixed reason 'task canceled in Bob', and marks the note Dropped ('task canceled' or 'N commit(s) landed') only when SASE says nothing is left. Nothing launches while it waits, and an unused approved launch is taken back. Killed agents, canceled swarms and canceled child epics no longer read Failed; a bead canceled in SASE reads 'bead canceled'. Ledger schema is v14 (upstream took v13). sase: bind_turn_bead, which sase bob claim uses, records the launch bead, and the runner's metadata rewrite keeps it. Canceling only the child epic in SASE still reads 'Failed · epic canceled', because nobody canceled the bob bead. Verified: 78 cancel tests that run whole ticks (sync catch, stale copy, reopen, a crash at each step, swarm, child epic, landed commit, [x], older SASE), contract tests in which the real SASE kills a real process that claimed the bead, and both bob reads on the real binary. sase-bob check: 2798 passed, 13 failed, the same 13 as on the clean base (sase-22t, sase-22k, and the host-config note). sase check: 70692 passed, 3 KNOWN failures (sase-21i).

## Dependencies

- **Depends on:** [sase-249.1.4](sase-249.1.4.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [sase-249.1.6](sase-249.1.6.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-249.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.5/README.md) | [sase-249.1.5](sase-249.1.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0f13f9a`](https://github.com/sase-org/sase/commit/0f13f9a48ecb6da5b4e5840c9ea0f84f3978dadf) | feat(bead): make a bead that an agent claims its launch bead | [sase-249.1.5](sase-249.1.5.md) | 2026-12-24 17:38:25 EST |
| sase-bob | [`sase-bob@0fbc852`](https://github.com/bobs-org/sase-bob/commit/0fbc8526d73e4ddb2b733ff40ca895143a38dd51) | feat(dispatch): cancel the bead when its Bob task is canceled | [sase-249.1.5](sase-249.1.5.md) | 2026-12-24 17:39:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-249.1.5][1] | Check notes and state before closing | 4 |
| read-by | [agent:sase-249.1.6][2] | See what the previous phase delivered for the Obsidian path | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.6/README.md

<!-- sase:referenced-by:end -->
