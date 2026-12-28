# Bead: sase-25r.1.5 — Attach the bead before the agent can launch

[Bead Pages](../README.md) / [sase-25r.1](sase-25r.1.md) / sase-25r.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-25r.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-25r.plan.md) · **Assignee:** `sase-25r.1.5` · **Size:** medium
**Created:** 2026-12-27 12:28:41 EST · **Closed:** 2026-12-27 17:25:52 EST
**Plan:** [202612/attach\_existing\_bead.md](https://github.com/sase-org/sase--plans/blob/main/202612/attach_existing_bead.md)

## Description

attach: stamp works_on on the drafted bead, attach the bead at the claim step so that only one run wins across machines, recheck it at launch, cover sase bob claim, and tell the agent what to do.

## Notes

[2026-12-27T21:40:40Z · sase-25r.1.5] PROPOSED FOLLOW-UP: Align the seven sase-bob redo hold assertions with current routing and drift messages — see sase-22t and sase-22k. Clean 7532733 and this phase both report "store visibility unknown" instead of "destination not dispatchable" once and "task changed" instead of "changed" six times in tests/test_reactions.py.

[2026-12-27T21:41:25Z · sase-25r.1.5] PROPOSED FOLLOW-UP: Isolate the child interpreter configuration in tests/test_macro_workflow.py — see sase-22u. The same six bind and post-step tests fail here and on clean sase-bob 7532733 under the host configuration (already_bound). All 14 pass with HOME and XDG_CONFIG_HOME set to empty test directories.

[2026-12-27T22:25:52Z · sase-25r.1.5] Implemented #for attachment in sase-bob before binding, with published-ID recovery, loser withdrawal, wait and cancellation handling, launch recheck, manual claim and macro safeguards, and shared agent instructions. All 29 new cases passed, including both push orders on two clones, interruption after each step, renumbering, two hosts and two tasks in one tick. Ruff, formatting, mypy and git diff --check passed. Check 52b6728f1ddc8a8d4d49ada55b1175c6 reached 92.43% coverage with 3620 passed, 126 skipped and only 13 failures reproduced on clean 7532733. Follow-ups recorded for sase-22t, sase-22k and sase-22u. All 14 macro tests passed with isolated config. No epic symbols remain.

## Dependencies

- **Depends on:** [sase-25r.1.2](sase-25r.1.2.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [sase-25r.1.3](sase-25r.1.3.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-25r.1.6](sase-25r.1.6.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-25r.1.8](sase-25r.1.8.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-25r.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.5/README.md) | [sase-25r.1.5](sase-25r.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@8726cc9`](https://github.com/bobs-org/sase-bob/commit/8726cc9cd8945c369cfaa72a0ec1cbffefd7eb06) | feat(dispatch): attach Bob runs to existing beads before binding | [sase-25r.1.5](sase-25r.1.5.md) | 2026-12-27 17:26:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25r.1.3][1] | Check sibling phase status and notes | 1 |
| read-by | [agent:sase-25r.1.5][2] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-25r.1.6][3] | Identify the verified sase-bob check environment and any known base failures affecting follow tests | 1 |
| read-by | [agent:sase-25r.1.7][4] | See sibling phase scope/notes for the cards phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.7/README.md

<!-- sase:referenced-by:end -->
