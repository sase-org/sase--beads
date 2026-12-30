# Bead: sase-27k.1.8 — Ask for the read at the right moment and show misses

[Bead Pages](../README.md) / [sase-27k.1](sase-27k.1.md) / sase-27k.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27k.plan.md) · **Assignee:** `sase-27k.1.8` · **Size:** medium
**Created:** 2026-12-29 13:13:46 EST · **Closed:** 2026-12-30 03:28:23 EST
**Plan:** [202612/cross\_project\_memory\_reads.md](https://github.com/sase-org/sase--plans/blob/main/202612/cross_project_memory_reads.md)

## Description

prompt: make `sase repo open` suggest one audited command, show "memory not read" in the WORKSPACES lane, and update both skills.

## Notes

[2026-12-30T07:28:22Z · sase-27k.1.8] PROPOSED FOLLOW-UP: Fresh sase_<N> workspaces fail just _lint-symvision on sase-bob URI pragmas when sase-bob is not open — sase-bob has auto_clone: false, so Justfile --external-repo-path sase/repos/linked/sase-bob is absent and symvision falls back to stale ~/.cache/symvision/external-repos (8 pragma errors in host_completion.py, running_bead_claim.py, bead_binding.py, approved_launch.py); opening sase-bob fixes it. Corroborates sase-280 (same fallback in nested checkouts).

[2026-12-30T08:27:53Z · sase-27k.1.8] PROPOSED FOLLOW-UP: Pre-existing GIT_EDITOR=false git rebase --continue failures (tracked by sase-200) — during sase tool run check (f9591b725f22bedd9f61ca8f6cdf765d), all 21 lint/fmt/validate/docs stages and 20,977 tests passed; all 14 bead/sdd_store failures (test_bead_changes_tracking.py, test_bead_note_interrupt.py, test_epic_launch_collision_chain.py, test_stream_integrity.py, test_sync_conflict_replay.py, test_sidecar_clone_pull_refresh.py) failed under ambient GIT_EDITOR=false and passed 101/101 when rerun with GIT_EDITOR=true.

[2026-12-30T08:28:23Z · sase-27k.1.8] Implemented phase prompt: replaced sase repo open's two stderr hints with the single audited 'sase memory read -p <target> AGENTS.md -r "<why>"' command (silent when no authored memory or AGENTS.md; non-SASE provider-ref disclaimer; file-name fallback outside agent runs), recorded memory_prompted/memory_target_project on owned and observed open markers (stripped on inheritance), rendered display-only WORKSPACES lane status markers ('memory read HH:MM' green, 'memory not read' dim or bold amber when the run changed that repo, silent when unprompted/unready/saturated at 50 reads), updated sase_memory_read.md and sase_repo.md skill sources plus workspaces.md and memory.md docs, deferred agents_view imports in selector.py/selector_render.py to restore the TUI startup import budget, and added unit + PNG snapshot coverage (120x40 and 70x40). Verified via sase tool run check (f9591b725f22bedd9f61ca8f6cdf765d: all 21 fmt/lint/validate/docs stages + 20,977 tests passed; fixed the 1 visual host-path test failure by switching /home/u -> /home/visual and re-verified test_visual_fixture_host_paths.py, ruff/fmt-py-check, and two consecutive fix-tui-screenshots --check runs including TZ=UTC with unchanged=2; all 14 remaining bead/sdd_store failures are ambient GIT_EDITOR=false rebase-continue failures tracked by sase-200 and passed 101/101 under GIT_EDITOR=true).

## Dependencies

- **Depends on:** [sase-27k.1.7](sase-27k.1.7.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-27k.1.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.8/README.md) | [sase-27k.1.8](sase-27k.1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f943d8a`](https://github.com/sase-org/sase/commit/f943d8a0486a09ae06fb0e12ebbb994ec1e155c3) | feat(memory): prompt audited AGENTS.md reads on repo open and show misses | [sase-27k.1.8](sase-27k.1.8.md) | 2026-12-30 05:25:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-27k.1.8][1] | Verify every single phase deliverable and requirement against implementation | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.8/README.md

<!-- sase:referenced-by:end -->
