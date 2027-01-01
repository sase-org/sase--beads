# Bead: sase-2a0.1.3 — The line reaches epics and the approval panel

[Bead Pages](../README.md) / [sase-2a0.1](sase-2a0.1.md) / sase-2a0.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2a0.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2a0.plan.md) · **Assignee:** `sase-2a0.1.3` · **Size:** medium
**Created:** 2026-12-31 11:19:32 EST · **Closed:** 2027-01-01 12:46:54 EST
**Plan:** [202612/queue\_role\_kwarg.md](https://github.com/sase-org/sase--plans/blob/main/202612/queue_role_kwarg.md)

## Description

epics: write the line into every phase and lander prompt, add -q/--queue to sase bead work, keep it through recovery, and show it in the approval panel.

## Notes

[2027-01-01T17:46:29Z · sase-2a0.1.3] PROPOSED FOLLOW-UP: a tale coder that cannot join its planner session loses the planner role line — the standalone path of src/sase/main/plan_direct_approval_launch.py (sase plan approve and sase bead work <tale>) hands on the launch bead but not queue_roles. Seen by reading the code, not reproduced; phase reach may already cover it.

[2027-01-01T17:46:45Z · sase-2a0.1.3] PROPOSED FOLLOW-UP: lint (symvision) fails with nine "does not reference symbol" errors in a workspace where the linked sase-bob repo was never opened — the recipe passes --external-repo-path to a directory that does not exist. "sase repo open sase-bob" fixed it with no code change. Seen in tool run a047df2f421e9db272cdf2f0edc55296.

[2027-01-01T17:46:54Z · sase-2a0.1.3] Role lines reach epics, recovery and the approval panel. sase bead work -q/--queue is parsed, checked before any bead is created or reserved, written into every phase and lander prompt, summarized, and in --json. -c and -W also replace that value in the worker line (typed_reach = yes). Approval takes the lines from the planner's record, so the saved and printed commands have them. Recovery and re-arm now keep -c, -W and -q from the creator's saved command, else the newest agent's lines, else they log it. Custom Approval shows 'Default · 0.5x = 16 units (role line)'. Verified: sase tool run check passed (bda7fa3b9d8e22f0f656b2b9c13552ea); one approval test was added after it and passed with ruff and mypy. tests/test_bead/test_work_queue_roles.py covers the three release blockers. Real dry runs of this epic showed the lines, and recovery_work_command returned its saved --capacity 0.75x. One PNG golden added, 26 unchanged. Docs: bead-work.md was at its word cap, so the queue options moved to the new bead-work-queue.md. Not done: a live epic launch under a line, which the landing step covers. No sase-core change was needed.

## Dependencies

- **Depends on:** [sase-2a0.1.1](sase-2a0.1.1.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-2a0.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.3/README.md) | [sase-2a0.1.3](sase-2a0.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7590e75`](https://github.com/sase-org/sase/commit/7590e75557ed4c7cc7c9018332d7162004f8f05e) | feat(bead): carry %queue role lines into epics and the approval panel | [sase-2a0.1.3](sase-2a0.1.3.md) | 2027-01-01 14:33:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-2a0.1.3][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.3/README.md

<!-- sase:referenced-by:end -->
