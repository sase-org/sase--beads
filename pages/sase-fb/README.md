# Bead: sase-fb — Stop silently losing agent bead closes written in ephemeral workspaces

[Bead Pages](../README.md) / sase-fb

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.t9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.t9/README.md) · **Assignee:** `sase-fb.land`
**Created:** 2026-08-05 15:45:38 EDT · **Closed:** 2026-08-05 18:36:40 EDT
**Plan:** [202608/bead\_close\_publication\_loss.md](https://github.com/sase-org/sase--plans/blob/main/202608/bead_close_publication_loss.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/bead_close_publication_loss.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/bead_close_publication_loss.md

<!-- sase:links:end -->

## Description

A `sase bead close` run by an agent inside a numbered workspace either reaches the canonical bead store or fails loudly. The CLI never prints `✓ Closed` for a mutation that exists only in a workspace-local sidecar clone, workspace eviction can never destroy unpublished canonical bead commits, and the post-completion finalizer verifies published state instead of the local projection.

## Notes

[2026-08-05T22:31:19Z · sase-ff] DISCOVERED ISSUE: independently reproduced while completing sase-ff. `just check` still fails at the lint (symvision) step with 'Unused public functions/classes ... progress_fingerprint in src/sase/llm_provider/commit_finalizer_git.py'. Confirmed via `git stash` that this reproduces on a clean master checkout (unrelated to sase-ff's test-only change), so it's still unresolved. This corroborates the existing PROPOSED FOLLOW-UP note on sase-fb.3, which attributes it to commit 840cdff10 and gives the fix (add progress_fingerprint to the existing 'from .commit_finalizer_git import (...)' block and call it unqualified instead of via the module alias).

[2026-08-05T22:36:40Z · sase-fb.land] VERIFIED (steps 1-2): Re-read all 3 phase beads and diffed their close notes against actual source. publish (sase-fb.1, commit 99eedf749): verify_bead_store_published/ensure_bead_mutation_published/BeadPublicationError all present in cli_common.py/_sync_diagnostics.py/sync.py, wired into both the Python mutation lane and the Rust fast-path lane exactly as described. evict (sase-fb.2, commit d1b6f01a9): _workspace_bead_store_dirs/_bead_store_repo_root/WorkspaceBeadEvictionRefused present in runner_workspace.py, barrier wired before clear_workspace_repos(). finalize (sase-fb.3, commit 980bdd337): _auto_commit_bead_state/BeadStateSyncOutcome/_fail_on_unpublished_bead_state present in commit_finalizer.py + commit_finalizer_types.py, commit_instructions.py no longer tells agents to verify a close via a local-store read. (My first pass on this flagged fb.3 as unimplemented — that was my own stale local checkout, not a real gap; confirmed correct after `git pull`, cross-checked against the still-running sase-fb.3-1 agent's live artifacts, and its actual pushed commit.) All 29 phase-specific regression tests pass; full `just test` is clean (25923 passed, 7 skipped, 0 failed); ruff/mypy/keep-sorted/pyscripts/changelog all pass. _print_close_results runs after the mutation context manager, so BeadPublicationError preempts '✓ Closed' — acceptance criteria 1-4 hold structurally and by test.

INTEGRATE (step 2): first epic commit is d1b6f01a9 (16:25 EDT); reviewed every non-epic commit from there to HEAD after pulling latest master. Root cause 1's owner, epic sase-fa, landed push_sdd_store_after_commit falling through to push_bead_work_launch(store.repo_root) for sidecar stores — confirmed in _commit_store.py — so sase-fb.1's verification helper correctly sits above it with nothing left to re-fix. The only other shared-file commit, 840cdff10 (finalizer async-wait-deadlock fix, unrelated plan), was correctly rebased against by sase-fb.3-1's commit. Remaining non-epic commits (bead-creation-time display features under sase-fc, an artifact-file plans-reference fix) touch disjoint code. No conflicts or duplication found.

FOLLOW-UPS: collected 4 PROPOSED FOLLOW-UP notes across fb.1/fb.2/fb.3 plus the plan's own flagged adjacent issue. (1) test_concurrent_bead_mutations_wait_past_the_old_lock_timeout load-flake (fb.1, fb.2): already the long-running duplicate sase-e2 (+20 reports, in-progress) — added a +1 with combined fb.1/fb.2 evidence, now +21. (2) test_inline_metadata_search_commit_repeat_q_and_passthrough load-flake (fb.1): consolidated umbrella sase-ct (superseded sase-dg) — added a +1, now +7. (3) symvision progress_fingerprint unused-symbol failure from unrelated commit 840cdff10 (fb.3): sase-fa's land agent had already filed sase-fj minutes earlier with an identical diagnosis — added a corroborating +1. (4) _MUTATING_VERBS omitting "note" (the plan's explicitly-flagged adjacent write-sandbox-bypass issue, not caused by this epic): no existing duplicate or causally-linked active epic, so filed as new task sase-fl (size small) via /sase_new_task. No proposal was declined; all four were genuine and are now tracked.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-fb.1](sase-fb.1.md) | Make every bead-store mutation publication-verified before the CLI reports success | ✓ closed | medium | 2026-08-05 | 1 | 1 |
| [sase-fb.2](sase-fb.2.md) | Refuse to evict a workspace sidecar clone that holds unpublished bead commits | ✓ closed | medium | 2026-08-05 | 1 | 1 |
| [sase-fb.3](sase-fb.3.md) | Verify published bead state in the post-completion finalizer | ✓ closed | small | 2026-08-05 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-fb: Stop silently losing agent bead closes written in ephemeral workspaces [closed]"]
    n1["sase-fb.1: Make every bead-store mutation publication-verified before the CLI reports success [closed]"]
    n2["sase-fb.2: Refuse to evict a workspace sidecar clone that holds unpublished bead commits [closed]"]
    n3["sase-fb.3: Verify published bead state in the post-completion finalizer [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-fb.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fb.1/README.md) | [sase-fb.1](sase-fb.1.md) | 1 |
| [bbugyi200.athena.sase-fb.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fb.2/README.md) | [sase-fb.2](sase-fb.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d1b6f01`](https://github.com/sase-org/sase/commit/d1b6f01a9e1ae04bb912cb17f360aaafd6b9df25) | fix(axe): refuse to evict workspace sidecar clones holding unpublished bead commits | [sase-fb.2](sase-fb.2.md) | 2026-08-05 16:25:27 EDT |
| sase | [`99eedf7`](https://github.com/sase-org/sase/commit/99eedf74912088e92a3e8b3cbf0786bf83b85633) | fix(bead): verify bead-store mutations are published before reporting success | [sase-fb.1](sase-fb.1.md) | 2026-08-05 17:17:36 EDT |
