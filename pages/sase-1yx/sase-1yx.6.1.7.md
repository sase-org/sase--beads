# Bead: sase-1yx.6.1.7 — sase · sase bead return and pre-acceptance return validation on every close path

[Bead Pages](../README.md) / [sase-1yx.6.1](sase-1yx.6.1.md) / sase-1yx.6.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.md) · **Assignee:** `sase-1yx.6.1.7` · **Size:** large
**Created:** 2026-12-16 10:48:48 EST · **Closed:** 2026-12-16 20:34:07 EST
**Plan:** [202612/bob\_loop\_epic3\_enforcement.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic3_enforcement.md)

## Description

sase-return: add sase bead return, validate the return before sase final submit and prepare accept a close, and prove the commit, no-code, staged-handoff, delegated-land and recovery paths refuse a done-close without a return.

## Notes

[2026-12-16T17:20:41Z · bryanbugyi34@gmail.com] NO COMMIT (unexplained): no qualifying commit and no NO_COMMIT_REASON (agent sase-1yx.6.1.7--plan)

[2026-12-17T01:33:52Z · sase-1yx.6.1.7.1.land] PROPOSED FOLLOW-UP: [memory] sase_beads.md close semantics gap — the Closing section does not document return-enforcement refusals (done-close without a return exits 2 with the sase bead return remedy, exemptions for canceled/superseded/force non-done/already-closed, or delegated withheld parents); update sase/memory/sase_beads.md via /sase_memory_write so workers learn the remedy before closing. [from sase-1yx.6.1.7.1.3]

[2026-12-17T01:34:29Z · sase-1yx.6.1.7.1.land] LANDED (handoff for sase-1yx.6.1.9 bridge-returns): verified by sase-1yx.6.1.7.1.land that child epic sase-1yx.6.1.7.1 completed every sase-return deliverable. Note #1 NO COMMIT (unexplained) is the planning turn that authored the child epic; the code landed through it. Commits: sase-core 75538db2; sase fa10cef62c, b1cbeb07d6, 721287cb1c, 4df43b5d33 (master e56a25d632). Pin 45f8d41f contains 6b727246 and 75538db2. Checks: sase tool run check e9cc0242524b001a98966e27bed1b305 succeeded on the combined tree; every required path (commit submit, clean-tree no-code close, staged prepare, delegated land/cascade, checkpoint recovery, exempt canceled/superseded/force closes, unstamped control) has a passing test. CLI: sase bead return ID -o/--outcome {done,partial,declined} -s/--summary TEXT -v/--verify TEXT (-e/--evidence REF ... | -n/--no-evidence REASON); a done close or update --status closed without one exits 2 with that remedy. Python: Issue.close_requires_return: bool (default False) and Issue.return_record: BeadReturn | None; BeadProject.record_return(issue_id, *, outcome, summary, verify, evidence=(), no_evidence=None); show JSON keys close_requires_return and return plus bead_return_facts_schema_version=1; typed project.create(..., task_type=slug) stamps from the registry spec close.require_evidence even when the type is not agent-creatable. Still inert: no type opts in yet.

## Dependencies

- **Depends on:** [sase-1yx.6.1.3](sase-1yx.6.1.3.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [sase-1yx.6.1.9](sase-1yx.6.1.9.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.6.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.7.md) | [sase-1yx.6.1.7](sase-1yx.6.1.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.6.1.7.1.land][1] | Confirm the cascade close and its notes | 2 |
| read-by | [agent:sase-1yx.6.1.land][2] | Need the child scope and notes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.7.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.land.md

<!-- sase:referenced-by:end -->
