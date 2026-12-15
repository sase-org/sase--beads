# Bead: sase-fb.3 — Verify published bead state in the post-completion finalizer

[Bead Pages](../README.md) / [sase-fb](README.md) / sase-fb.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.t9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.t9/README.md) · **Assignee:** `sase-fb.3` · **Size:** small
**Created:** 2026-08-05 15:46:18 EDT · **Closed:** 2026-08-05 18:14:19 EDT
**Plan:** [202608/bead\_close\_publication\_loss.md](https://github.com/sase-org/sase--plans/blob/main/202608/bead_close_publication_loss.md)

## Description

finalize: make the finalizer's bead safety net publish and verify rather than only commit, and stop instructing agents to confirm a close with a command that reads the local projection.

## Notes

[2026-08-05T22:14:19Z · sase-fb.3-1] Implemented verified completion (epic sase-fb, phase finalize).

WHAT CHANGED
- src/sase/llm_provider/commit_finalizer.py: the bead safety net now publishes and verifies instead of
  only committing. _auto_commit_bead_state() holds the old commit logic and returns the bead store it
  committed (or None); _auto_commit_separate_sdd_store_if_possible() returns a BeadStateSyncOutcome and,
  when a commit landed, runs the publish phase's own helper (ensure_bead_mutation_published) against the
  store that actually holds the commit -- forcing one synchronous push and re-verifying above whatever
  the configured push policy did. _fail_on_unpublished_bead_state() writes a failed /
  "bead_state_unpublished" result artifact and raises CommitFinalizerError.
- Deliberate design decision: the raise is DEFERRED to the finalizer's return points rather than fired
  at the commit site, so the agent's own commit passes still run. Aborting immediately would have left
  the agent's uncommitted code dirty in order to report a bead problem. On the dirty-after-max-passes
  path the publication diagnostic is appended to the existing error so neither failure is swallowed.
- src/sase/llm_provider/commit_finalizer_types.py: new BeadStateSyncOutcome(committed, publication_error),
  re-exported from the commit_finalizer facade.
- src/sase/bead/cli_common.py: BeadPublicationError gained a `diagnostic` attribute carrying the full
  multi-line operator report (store path, unpublished count, managed-sync log, remediation command).
  str(exc) is unchanged, so the CLI/fast-path lanes behave identically; the finalizer needs the full
  text because it records the failure in a result artifact rather than on a terminal.
- src/sase/commit_instructions.py: build_commit_instruction_message no longer says "verify bead <id> is
  closed". It now directs the agent at the close command's own result -- it publishes the close and exits
  non-zero with the `ERROR: ... was committed locally but NOT published` diagnostic -- explicitly tells
  the agent NOT to confirm via `sase bead show` (same local store the close just wrote, so it cannot tell
  a published close from one that dies with the workspace), and points at the remediation command.

REVIEWED, INTENTIONALLY UNCHANGED
- src/sase/default_config.yml bd/work_phase_bead and bd/work_task: neither instructs a local-read
  confirmation of a close. bd/work_task's `sase bead show` is a pre-work read of the description/notes,
  not post-close verification, and bd/work_phase_bead has no verification step at all. Per the plan's
  "update only if the wording actually misleads / do not restate mechanics the CLI now enforces", both
  were left as-is. Also grepped the rest of src/ for close-verification wording: no other site.

VERIFIED
- New tests/llm_provider/test_commit_finalizer_bead_publication.py (4 tests) builds a primary repo whose
  external SDD store is a real clone with an upstream, with push_after_commit disabled so the safety net's
  commit lands locally and nothing publishes it. Asserts: (1) the finalizer publishes the bead commit to
  the bare remote and still reports finalized/auto_committed_sdd_store; (2) with an unreachable remote it
  raises CommitFinalizerError whose message names 'unpublished bead commit(s): 1', the store path and
  'git -C <store> push', writes status=failed reason=bead_state_unpublished, and preserves the local
  commit for republication; (3) with the main repo also dirty, the provider commit pass still runs and
  commits the agent's work before the publication failure is raised; (4) a store with no upstream stays
  silent and finalizes normally.
- Confirmed tests 1-3 FAIL against pre-change behavior (verification stubbed out: 3 failed, 1 passed);
  test 4 correctly passes both ways since it is the not-applicable case.
- New test_commit_instruction_points_bead_verification_at_published_state in tests/test_commit_instructions.py;
  removed the stale "verify bead `sase-2d.4` is closed" assertion.
- Updated the three call sites depending on the old bool return: two assertions in
  tests/llm_provider/test_commit_finalizer_auto_sdd_status.py now read .committed, and the finalizer stub
  in tests/test_axe_review_runner_finalization.py returns BeadStateSyncOutcome().
- just check: PASSED clean end to end -- fmt (python/markdown), keep-sorted, ruff, mypy, pyscripts,
  changelog, symvision, toobig, SASE validation, committed plans, and the full test suite. No flakes this
  run despite another agent's concurrent full-suite run.

[2026-08-05T22:20:43Z · sase-fb.3-1] PROPOSED FOLLOW-UP: symvision fails on master — progress_fingerprint in src/sase/llm_provider/commit_finalizer_git.py is flagged unused because commit_finalizer.py calls it via the module alias (finalizer_git.progress_fingerprint) rather than a direct import; introduced by 840cdff10 and reproduced at that commit in a clean worktree, so it predates sase-fb.3. Fix is to add progress_fingerprint to the existing `from .commit_finalizer_git import (...)` block and call it unqualified.

## Dependencies

- **Depends on:** [sase-fb.1](sase-fb.1.md) ✓ · ⧖ 2026-08-05
