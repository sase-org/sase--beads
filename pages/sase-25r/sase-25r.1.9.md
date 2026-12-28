# Bead: sase-25r.1.9 — Prove the whole flow against real stores

[Bead Pages](../README.md) / [sase-25r.1](sase-25r.1.md) / sase-25r.1.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-25r.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-25r.plan.md) · **Assignee:** `sase-25r.1.9` · **Size:** medium
**Created:** 2026-12-27 12:28:43 EST · **Closed:** 2026-12-27 20:30:44 EST
**Plan:** [202612/attach\_existing\_bead.md](https://github.com/sase-org/sase--plans/blob/main/202612/attach_existing_bead.md)

## Description

prove: add end-to-end tests with real sase bead stores for both close paths, two machines, a crash after every step, redo, cancel and sase bob add, and fix what they find.

## Notes

[2026-12-28T01:29:43Z · sase-25r.1.9] PROPOSED FOLLOW-UP: Verify the six existing sase-bob macro workflow failures on athena as well as apollo (sase-22u) — all six test_macro_workflow.py failures in check 6c1d82f58d6a6802950bc8b8dfda7eb3 reproduced with the same assertions on clean 9359263, including already_bound instead of task_closed and bob_missing.

[2026-12-28T01:30:04Z · sase-25r.1.9] PROPOSED FOLLOW-UP: Update the six stale recipe hold assertions in tests/test_reactions.py (sase-22t) — check 6c1d82f58d6a6802950bc8b8dfda7eb3 and clean sase-bob 9359263 both returned “task changed” where the tests expect “changed”.

[2026-12-28T01:30:23Z · sase-25r.1.9] PROPOSED FOLLOW-UP: Recheck test_redo_rechecks_route_before_retrying_failed_draft (sase-22k) — the same node now returns “store visibility unknown” where “destination not dispatchable” is expected. Check 6c1d82f58d6a6802950bc8b8dfda7eb3 and clean sase-bob 9359263 both reached this assertion, past the earlier Directory.stores error.

[2026-12-28T01:30:44Z · sase-25r.1.9] Verified 22 new source-backed sase-bob cases plus 22 existing crash, live-update and redo cases. Real Git stores and debug Bob covered direct and epic atomic delivery, partial/declined/keep, both cancellation paths, redo ownership and supersession, single-host and two-host contention, seven crash boundaries, finalizer recovery and retry, repeated add and unsupported SASE. No epic symbols. Check 6c1d82f58d6a6802950bc8b8dfda7eb3 passed lint and typing, with 92.47% coverage and 3,689 passed, 148 skipped. All 13 failures matched clean 9359263 by node and assertion. Follow-ups recorded for sase-22u, sase-22t and sase-22k.

## Dependencies

- **Depends on:** [sase-25r.1.6](sase-25r.1.6.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [sase-25r.1.8](sase-25r.1.8.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-25r.1.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.9/README.md) | [sase-25r.1.9](sase-25r.1.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@6106921`](https://github.com/bobs-org/sase-bob/commit/6106921a07516fc15834350bd1abff3c5df9f89c) | test(e2e): verify Bob work on existing beads across dispatch and recovery | [sase-25r.1.9](sase-25r.1.9.md) | 2026-12-27 20:31:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25r.1.7][1] | See sibling phase scope/notes for the cards phase | 1 |
| read-by | [agent:sase-25r.1.9][2] | Verify acceptance criteria and any notes before the final checks | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.7/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.9/README.md

<!-- sase:referenced-by:end -->
