# Bead: sase-25r.1.3 — Read the bead from the sase block, route by it, and refuse bad ones

[Bead Pages](../README.md) / [sase-25r.1](sase-25r.1.md) / sase-25r.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-25r.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-25r.plan.md) · **Assignee:** `sase-25r.1.3` · **Size:** medium
**Created:** 2026-12-27 12:28:41 EST · **Closed:** 2026-12-27 13:57:42 EST
**Plan:** [202612/attach\_existing\_bead.md](https://github.com/sase-org/sase--plans/blob/main/202612/attach_existing_bead.md)

## Description

syntax: ship the #for macro in sase-bob, route by the bead, write a clear warning row for each bad case, show the result in preview and doctor, and refuse to launch until attaching works.

## Notes

[2026-12-27T18:57:16Z · sase-25r.1.3] PROPOSED FOLLOW-UP: sase-bob main is red without this work — 13 unit tests (6 in tests/test_macro_workflow.py, 7 redo tests in tests/test_reactions.py) fail on clean fe6c1e8, and about 100 more fail in CI because .github/workflows/ci.yml never installs sase-research-artifacts, which the research tests need (tests/e2e/README.md says so).

[2026-12-27T18:57:24Z · sase-25r.1.3] PROPOSED FOLLOW-UP: four sase-bob e2e cases fail on clean fe6c1e8 — the three in tests/e2e/test_real_sase_capture.py see two extra bob calls, and test_real_privacy_sentinels_cover_return_redo_grants_and_logs finds no recorded research lead.

[2026-12-27T18:57:42Z · sase-25r.1.3] sase-bob now ships #for, routes by the bead ID, writes every warning row in the plan, shows `for` in preview, and reports sase_block.for in doctor. Scan checks the bead too. Every #for task is still refused until attach lands. For attach: replace sase_api.bead_attach_available(), which returns False today; ScanItem.for_bead carries the bead and its close value, and BeadRecord already has issue_type, tier, dependencies and works_on. Verified: ruff, format and mypy pass, coverage 92.57%, and 3591 unit tests pass. The gate itself exits 1 on 13 unit tests that also fail on clean fe6c1e8. E2E with a debug bob: 116 pass, and the 4 failures also fail on the clean tree. Preview was checked against the real project list and bead store with made-up tasks.

## Dependencies

- **Blocks:** [sase-25r.1.5](sase-25r.1.5.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-25r.1.7](sase-25r.1.7.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-25r.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.3/README.md) | [sase-25r.1.3](sase-25r.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@7532733`](https://github.com/bobs-org/sase-bob/commit/753273331d069e7a69a715937dcf316e8f8eb4a7) | feat(dispatch): read the bead a task works on from its sase block | [sase-25r.1.3](sase-25r.1.3.md) | 2026-12-27 13:58:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25r.1.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-25r.1.5][2] | Identify the existing task IDs for clean-base failures previously observed in sase-bob | 1 |
| read-by | [agent:sase-25r.1.7][3] | See sibling phase scope/notes for the cards phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.7/README.md

<!-- sase:referenced-by:end -->
