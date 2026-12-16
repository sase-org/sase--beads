# Bead: sase-1yu.6 — Live sase final context advisory, reserved var, and skill guidance

[Bead Pages](../README.md) / [sase-1yu](README.md) / sase-1yu.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6w.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6w.plan.md) · **Assignee:** `sase-1yu.6` · **Size:** medium
**Created:** 2026-12-15 13:01:32 EST · **Closed:** 2026-12-15 16:30:46 EST
**Plan:** [202612/expected\_commit\_policy.md](https://github.com/sase-org/sase--plans/blob/main/202612/expected_commit_policy.md)

## Description

agent-guidance: publish a commit_expectation advisory with the fix-or-gate ladder in sase final context and document NO_COMMIT_REASON in the sase_var and sase_final skills and docs.

## Notes

[2026-12-15T21:27:01Z · sase-1yu.6] PROPOSED FOLLOW-UP: advisory is silent for any staged handoff, including a monitor with no --next — a clean commit-expected agent that stages a monitor with no follow-up and no prepared -f completion gets no advisory, yet settles unexplained ("ended at --mon settled (no --next)"); consider keeping the block when the staged handoff has no inheriting successor.

[2026-12-15T21:27:09Z · sase-1yu.6] PROPOSED FOLLOW-UP: deploy the edited /sase_var and /sase_final skill sources with `sase skill init --force` from a clean tree once this phase lands on master (the generated chezmoi SKILL.md copies stay stale until then).

[2026-12-15T21:27:22Z · sase-1yu.6] PROPOSED FOLLOW-UP: corroborate flake sase-1vm — test_run_host_registers_for_its_lifetime_and_removes_on_exit failed once in the escalated full test lane of sase tool run check 753449b4f229c586b08b860f3cc8c1ba (66244 passed) and passed 3/3 in isolation; unrelated to this phase.

[2026-12-15T21:27:49Z · sase-1yu.6] VERIFIED: the live commit_expectation advisory is in sase final context (commit_expectation_advisory.py, wired in _declaration_context.py, pretty-rendered in declaration_format.py). It sits outside the context wire and submission_required, and appears only with expected_commit_policy on, a required-mode stamp, a clean non-SDD tree, no staged handoff, and a live core projection that is not met. Unexplained blocks carry the A7 ladder ending in sase var set NO_COMMIT_REASON; explained ones report satisfied with the parse_no_commit_reason check. NO_COMMIT_REASON is documented in the sase_var skill, output-variables.md, and finalizers.md. Added the sase_final line and the bd/land_epic audit sentence (land_epic_audit=yes). Removed both sase-1yu.6 epic-symbol rows. tests/test_commit_expectation_advisory.py (20) and test_bead_macro_tags pass. sase tool run check: every lint stage green; full lane 66244 passed, 1 known flake (sase-1vm, passes 3/3 alone). Closing through bead_action close because the CLI close refuses until the Justfile change reaches origin/master.

[2026-12-15T21:30:46Z · sase-1yu.6] Closed by explicit `sase stitch create -B close` after create_commit landed 8e5c96d5c6 ("feat(finalizers): publish the commit_expectation advisory in sase final context"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-1yu.6` if more work remains.

## Dependencies

- **Depends on:** [sase-1yu.3](sase-1yu.3.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yu.9](sase-1yu.9.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yu.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.6/README.md) | [sase-1yu.6](sase-1yu.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8e5c96d`](https://github.com/sase-org/sase/commit/8e5c96d5c61865b1eddb3603c11cb4ab8e531781) | feat(finalizers): publish the commit\_expectation advisory in sase final context | [sase-1yu.6](sase-1yu.6.md) | 2026-12-15 16:29:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yu.3][1] | Check whether dependent phases are running concurrently and what record shape they expect | 1 |
| read-by | [agent:sase-1yu.5][2] | Check settlement record shape and sibling phase progress for coordination | 1 |
| read-by | [agent:sase-1yu.6][3] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yu.9][4] | Check sibling phase notes for acceptance-phase handoffs | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.9/README.md

<!-- sase:referenced-by:end -->
