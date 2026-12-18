# Bead: sase-1zz.2 — Fix deterministic Master Gate and recurring Full CI / qualification failures

[Bead Pages](../README.md) / [sase-1zz](README.md) / sase-1zz.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o2.md) · **Assignee:** `sase-1zz.2` · **Size:** medium
**Created:** 2026-12-17 16:41:35 EST · **Closed:** 2026-12-17 18:43:55 EST
**Plan:** [202612/publish\_next\_sase\_release.md](https://github.com/sase-org/sase--plans/blob/main/202612/publish_next_sase_release.md)

## Description

ci-fixes: split tests/llm_provider/test_agy_completion_guard.py below the toobig limit, provide SASE_AGY_PATH in test_provider_disable_smoke.py, and fix the recurring Full CI failures in test_refresh_warmup_gc.py, test_countdown_tick_gc.py, test_question_copy_panel.py, and test_swap_repro_native.py without weakening assertions.

## Notes

[2026-12-17T23:43:55Z · sase-1zz.2] Verified all 7 ci-fixes items for sase-1zz.2 (including shadow-removal race tracked by sase-1xu): just fix (fmt/ruff), just toobig, TZ=UTC just fix-tui-screenshots --check (31 passed, status=clean), 42 passed on split/smoke/cleanup/cycle-guard unit tests, 5/5 consecutive GC+panel runs (32 passed each), 10/10 consecutive test_swap_repro_native.py runs (14 passed each), and sase tool run check (run 3298b7cc0804e4bf4a449d32125d242b, 531/6204 files on 4 workers, 17m27s, exit 0).

## Dependencies

- **Blocks:** [sase-1zz.4](sase-1zz.4.md) ◐ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zz.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.2/README.md) | [sase-1zz.2](sase-1zz.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d611a69`](https://github.com/sase-org/sase/commit/d611a69e163ab68b5d9cd416e215740e325870f9) | fix(ci): resolve master-gate, GC, timing, native swap, and visual CI failures | [sase-1zz.2](sase-1zz.2.md) | 2026-12-17 18:45:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zz.2][1] | Check close_requires_return before finalizer | 4 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.2/README.md

<!-- sase:referenced-by:end -->
