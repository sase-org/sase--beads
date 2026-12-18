# Bead: sase-1zy.2 — Add honoured\_reasoning\_effort helper and stop persisting unhonored defaults

[Bead Pages](../README.md) / [sase-1zy](README.md) / sase-1zy.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1nx](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1nx.md) · **Assignee:** `sase-1zy.2` · **Size:** medium
**Created:** 2026-12-17 14:09:02 EST · **Closed:** 2026-12-17 18:16:16 EST
**Plan:** [202612/fix\_antigravity\_effort.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_antigravity_effort.md)

## Description

honoured-effort-writers: add honoured_reasoning_effort in the provider registry and clear unhonored non-explicit default effort across launch selection, runner metadata persistence, prompt step markers, accepted-plan follow-ups, and follow-up artifact inheritance while preserving explicit unsupported-effort errors.

## Notes

[2026-12-17T19:23:18Z · sase-1zy.2] PROPOSED FOLLOW-UP: split tests/llm_provider/test_agy_completion_guard.py (1014 lines > 1000 toobig limit on base tree; owned by toobig_split, cf. sase-1gn)

[2026-12-17T23:14:52Z · sase-1zy.2] PROPOSED FOLLOW-UP: override GIT_EDITOR=true alongside -c core.editor=true for non-interactive git rebase --continue — Antigravity exports GIT_EDITOR=false, which takes precedence over -c core.editor=true and causes 18 bead/sdd/vcs rebase-continue tests (e.g. test_concurrent_independent_append_still_merges) to fail identically on base tree (repro: run under GIT_EDITOR=false; all 18 pass with env -u GIT_EDITOR); affects src/sase/sdd/_repository_integration_repair.py, src/sase/agents_sync/publication_diverged_replay.py, src/sase/vcs_provider/plugins/_git_commit_sync.py, and src/sase/vcs_provider/plugins/_git_sync_ops.py

[2026-12-17T23:14:59Z · sase-1zy.2] PROPOSED FOLLOW-UP: avoid refreshing linked sase-core mid-just-check — sub-stages re-invoke _setup -> _refresh-sase-core-checkout so new sase-core commits arriving mid-check trigger repeated ~18m sase_core_rs release rebuilds inside a single just check run (3 rebuilds observed in ToolRun 95d7de2cd785c5795e8610de3cd2d665)

[2026-12-17T23:16:16Z · sase-1zy.2] Implemented honoured_reasoning_effort in provider registry and filtered unhonored non-explicit default reasoning_effort across launch selection, reservation redemption, runner re-exec/metadata build, workflow prompt-step launch/reconcile/markers, accepted-plan follow-ups, and follow-up artifacts while preserving explicit unsupported-effort LLMInvocationError. Verified: 74/74 targeted Phase 2 tests pass; just fix clean; sase tool run check (95d7de2cd785c5795e8610de3cd2d665) passed all 20 lint/fmt/mypy/symvision/validation stages and 67,093/67,111 tests with the only 18 failures caused by ambient GIT_EDITOR=false overriding -c core.editor=true (all 18/18 pass with env -u GIT_EDITOR; recorded as PROPOSED FOLLOW-UP); no --epic-symbol leftovers.

## Dependencies

- **Blocks:** [sase-1zy.3](sase-1zy.3.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zy.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zy.2/README.md) | [sase-1zy.2](sase-1zy.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`1c9d952`](https://github.com/sase-org/sase/commit/1c9d952040fe8a98ce207dd18594942728e49dfb) | feat(llm-provider): add honoured\_reasoning\_effort and drop unhonored defaults | [sase-1zy.2](sase-1zy.2.md) | 2026-12-17 18:17:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zy.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1zy.3][2] | Need phase 2 scope to avoid redo | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zy.2.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zy.3/README.md

<!-- sase:referenced-by:end -->
