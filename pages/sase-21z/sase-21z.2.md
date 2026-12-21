# Bead: sase-21z.2 — Bring back the delta-scaled fast path under a large dismissed snapshot

[Bead Pages](../README.md) / [sase-21z](README.md) / sase-21z.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7g.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7g.plan.md) · **Assignee:** `sase-21z.2` · **Size:** medium
**Created:** 2026-12-21 08:52:07 EST · **Closed:** 2026-12-21 11:11:41 EST
**Plan:** [202612/agents\_tab\_auto\_refresh.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md)

## Description

delta-fastpath: replace the dismissed-bundle bailout in _loading_delta_scaled.py with a cached dismissed-lookup index so 1-16 row exact deltas skip full-corpus prep; target p95 < 150 ms with an 80k-identity snapshot.

## Notes

[2026-12-21T16:11:25Z · sase-21z.2] PROPOSED FOLLOW-UP: just check lint (symvision) fails identically on the clean base tree - bead_binding.py and approved_launch.py pragmas reference sase-bob symbols (BeadBindingError, bind_turn_bead, launch_proc_status) the external repo no longer exports; needs a sase-bob pin advance or pragma refresh, unrelated to delta-fastpath.

[2026-12-21T16:11:41Z · sase-21z.2] Delta-fastpath done: try_scoped_worker_boundary checks only the <=16 incoming rows against a cached dismissed-lookup index (O(1) identity checks plus cross-delta cached suffix sets) instead of bailing on any nonempty dismissed bundle; genuinely dismissed/recovered incoming rows still fall back; unrelated dismissed_from_loader rows are carried through; content-search index is patched for affected rows only; ProjectSpec label refresh kept. Verified: 8 new tests in test_agents_tab_delta_fastpath_dismissed.py pass, 73 related tests pass, slow bench bench_agents_delta_prep_dismissed.py shows prep p95 113ms < 150ms budget with 80k dismissed + 80k bundle snapshot, ruff/mypy clean, just check gates pass except pre-existing symvision sase-bob drift that reproduces identically on the clean base (recorded as PROPOSED FOLLOW-UP).

## Dependencies

- **Depends on:** [sase-21z.1](sase-21z.1.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [sase-21z.5](sase-21z.5.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21z.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.2/README.md) | [sase-21z.2](sase-21z.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`df38707`](https://github.com/sase-org/sase/commit/df38707f9febea3e41b0c3a0ca85bf04b9097099) | feat(agents): delta-scaled fast path for dismissed bundles | [sase-21z.2](sase-21z.2.md) | 2026-12-21 11:13:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21z.2][1] | check notes and remaining work | 2 |
| read-by | [agent:sase-21z.6--1][2] | Need whether delta-fastpath left public unused symbols on purpose | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21z.6.md

<!-- sase:referenced-by:end -->
