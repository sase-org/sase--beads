# Bead: sase-24e.1.5 — Put the instructions on the bead in sase-bob

[Bead Pages](../README.md) / [sase-24e.1](sase-24e.1.md) / sase-24e.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-24e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-24e.plan.md) · **Assignee:** `sase-24e.1.5` · **Size:** medium
**Created:** 2026-12-23 21:52:33 EST · **Closed:** 2026-12-24 01:38:15 EST
**Plan:** [202612/bob\_agent\_instructions.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_agent_instructions.md)

## Description

bridge-bead: render inherited instructions into a new Instructions section at draft and redo, point the description at it, and refuse unreadable values before a bead exists.

## Notes

[2026-12-24T06:37:05Z · sase-24e.1.5] PROPOSED FOLLOW-UP: harvest stops all intake when bead text only mentions link syntax — mirror.leaks_links() cannot tell a real link from a sentence such as 'Never add http:// links', an unclosed '[[' or 'mailto:'. Harvest treats the match as a privacy trip and opens the breaker for every task. I confirmed that a task title 'Never add http:// links' matches. This phase avoids it for inherited instructions only (mirror._unlinked rewords the leftovers); task lines are unchanged so existing mirrors stay byte for byte the same. No bead I could find tracks it.

[2026-12-24T06:37:14Z · sase-24e.1.5] PROPOSED FOLLOW-UP: sase-bob's check is still red on clean main a442db5 — 14 tests fail there and with this phase, all already tracked: sase-22t (6 redo reason strings and test_v11_adds_mirror_digest_defaulting_to_null), sase-22k (test_redo_rechecks_route_before_retrying_failed_draft), sase-22u (6 test_macro_workflow tests on apollo). Missing sase-research-artifacts adds more failures, tracked in sase-20u. Please add this as evidence there rather than filing a new bead.

[2026-12-24T06:37:24Z · sase-24e.1.5] For sase-24e.1.7: mirror.render_instructions(request, policy, private_sources=, bound_beads=) returns the text for both the bead and the local prompt, or None. TaskProjection.instructions holds the bead text and stays out of digest(). scan.unreadable_instruction_refusals(request) returns one refusal per note bob cannot read. Intake refuses those tasks, but render_instructions leaves such a note out without saying so, so sase bob claim and the local prompt should report the refusals themselves.

[2026-12-24T06:38:15Z · sase-24e.1.5] Inherited agent_instructions now reach the bead's Instructions section at draft and redo; the description points at it, and an unreadable value is refused before a bead exists. Verified in sase-bob on base a442db5: guarded check lint and mypy clean, 2427 passed, coverage 90.61%, 14 failed. Those same 14 fail on clean main and are tracked in sase-22t, sase-22k and sase-22u. Real-binary e2e with a debug bob built from bob-cli 7209b3c03: 93 passed, 6 gateway tests skipped because no SASE_GATEWAY_BIN was set. No e2e case sets agent_instructions; two fixtures recorded from that bob cover its present and invalid output. After the check I only added one name to draft.py's __all__, then reran lint, mypy and the 580 affected tests.

## Dependencies

- **Depends on:** [sase-24e.1.2](sase-24e.1.2.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [sase-24e.1.7](sase-24e.1.7.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-24e.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.5/README.md) | [sase-24e.1.5](sase-24e.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@7c9e8b5`](https://github.com/bobs-org/sase-bob/commit/7c9e8b531303ccb69b7aa4ea4fb9f16fec03d19a) | feat(dispatch): put inherited agent instructions on the bead | [sase-24e.1.5](sase-24e.1.5.md) | 2026-12-24 01:39:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24e.1.5][1] | Need the phase scope and design file | 3 |
| read-by | [agent:sase-24e.1.7][2] | What the previous sase-bob phase landed and noted | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.7/README.md

<!-- sase:referenced-by:end -->
