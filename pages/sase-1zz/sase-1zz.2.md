# Bead: sase-1zz.2 — Fix deterministic Master Gate and recurring Full CI / qualification failures

[Bead Pages](../README.md) / [sase-1zz](README.md) / sase-1zz.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o2.md) · **Assignee:** `sase-1zz.2` · **Size:** medium
**Created:** 2026-12-17 16:41:35 EST
**Plan:** [202612/publish\_next\_sase\_release.md](https://github.com/sase-org/sase--plans/blob/main/202612/publish_next_sase_release.md)

## Description

ci-fixes: split tests/llm_provider/test_agy_completion_guard.py below the toobig limit, provide SASE_AGY_PATH in test_provider_disable_smoke.py, and fix the recurring Full CI failures in test_refresh_warmup_gc.py, test_countdown_tick_gc.py, test_question_copy_panel.py, and test_swap_repro_native.py without weakening assertions.

## Dependencies

- **Blocks:** [sase-1zz.4](sase-1zz.4.md) ◐ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zz.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.2/README.md) | [sase-1zz.2](sase-1zz.2.md) | 0 |
