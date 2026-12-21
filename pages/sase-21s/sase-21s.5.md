# Bead: sase-21s.5 — Research sidecar from the mirror

[Bead Pages](../README.md) / [sase-21s](README.md) / sase-21s.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7e.plan.md) · **Assignee:** `sase-21s.5` · **Size:** medium
**Created:** 2026-12-20 16:16:50 EST · **Closed:** 2026-12-21 13:42:31 EST
**Plan:** [202612/git\_mirror\_cache.md](https://github.com/sase-org/sase--plans/blob/main/202612/git_mirror_cache.md)

## Description

research: materialize research sidecars from the mirror instead of --reference-if-able plus --dissociate, for the research role only.

## Notes

[2026-12-21T17:27:29Z · sase-21s.5] Landed research sidecar from the mirror: numbered-workspace research sidecars (sase/repos/research) now clone from the per-host bare mirror when workspace.git_mirror_cache is on (sdd/_store_clone_mirror.py, threaded via git_mirror= through ensure_sidecar_sdd_clone/clone_sdd_store/staged_sdd_clone_replacement/clone_sdd_store_to_path). Key = research remote identity (github.com remotes key as v1/github/github.com/<owner>/<repo>, same as gh: opens; local paths key v1/local; other hosts use generic provider 'git'). Cold mirror is seeded by hardlinked git clone --bare --local of the origin-matched primary (alternates/shallow seeds rejected), then refspecs/URL reset and fetch --prune --prune-tags from the real remote. Serve = git clone --local as in mirror. Preserved: HTTP refusal, remote_clone_admission permit, deadlines, retry loop, cutover preservation and clean-only refresh; floor refusal never falls back, every other mirror failure falls back to --reference-if-able --dissociate. Telemetry: git_mirror_used on every attempt plus one sdd.clone.git_mirror record (git_mirror_fallback_reason on fallback). Plans/beads/hidden machine clones and the primary research clone are unchanged. Resolved all five sase-21s.5 --epic-symbol rows (mirror_store_key privatized; others consumed). Docs: contribute/sdd-storage.md, reference/config/workspace-behavior.md, config descriptions.

[2026-12-21T17:27:36Z · sase-21s.5] Verified: tests/sdd_store/test_research_git_mirror.py (15 tests: cache on/off, primary seed with primary-only branch/tag/commit pruned and seed pack hardlinked, missing primary, alternates seed rejected, warm refetch with tag deletion, mirror failure fallback telemetry, remote cutover launch+admitted, mirror-root floor refusal writes nothing and never falls back, plans/beads keep --dissociate, github key shared with gh:). sase tool run check 1405eebaab345d72de7e2cf91563ee5a: every stage green except symvision (only sase-21y ACE leftovers) and the escalated full test lane (68494 passed, 2 failed). Both failures were mirror-phase audit gaps, now fixed: git-mirror-fetch-pool horizon in managed_tmp_reaper and dir-op review entries for _git_mirror_git create_bare_mirror/serve_clone/_seed_bare_mirror; both tests pass after the fix, plus ruff/mypy/git diff --check on changed files.

[2026-12-21T17:27:44Z · sase-21s.5] PROPOSED FOLLOW-UP: just check lint (symvision) stays red on projected_detail_row_version and provider_badge_markup — already tracked by sase-21y (needs sase repo open sase-bob first, sase-20b); reproduces independent of this phase, which touched neither ACE file.

[2026-12-21T17:27:54Z · sase-21s.5] PROPOSED FOLLOW-UP: flaky test tests/core/test_disk_footprint_reap.py::test_proc_reap_preserves_pruned_effects_when_orphan_sweep_fails — failed once in a pytest -n 4 run of managed_tmp_reaper-related tests, passed alone twice and on the identical parallel rerun; unrelated to the mirror change.

[2026-12-21T17:28:03Z · sase-21s.5] PROPOSED FOLLOW-UP: research mirror keys non-github.com hosted remotes under a generic 'git' provider, so a GitHub Enterprise research remote does not share its mirror with gh: opens of the same enterprise repo — map hosts to providers through the workspace provider plugin if that sharing matters.

[2026-12-21T18:42:31Z · sase-21s.5] Closed by explicit `sase stitch create -B close` after create_commit landed def619b3eb ("feat(sdd): serve research sidecars from the per-host Git mirror"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-21s.5` if more work remains.

## Dependencies

- **Depends on:** [sase-21s.4](sase-21s.4.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [sase-21s.8](sase-21s.8.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21s.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21s.5/README.md) | [sase-21s.5](sase-21s.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`def619b`](https://github.com/sase-org/sase/commit/def619b3eba042286f23700e2fa4f50012857224) | feat(sdd): serve research sidecars from the per-host Git mirror | [sase-21s.5](sase-21s.5.md) | 2026-12-21 13:41:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pg][1] | Assess whether the sase-21s epic swarm is stalled | 1 |
| read-by | [agent:sase-21s.5][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1pg/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21s.5/README.md

<!-- sase:referenced-by:end -->
