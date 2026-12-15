# Bead: sase-bn — Isolate model-alias tests from parallel state leakage

[Bead Pages](../README.md) / sase-bn

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bn`
**Created:** 2026-07-31 08:42:26 EDT · **Closed:** 2026-07-31 09:11:11 EDT

## Description

Discovered in an unrelated refactor verification run with SASE_PYTEST_EXCLUDE_VISUAL=1 just test. Fourteen llm_provider alias tests failed on the same xdist worker because coder aliases resolved to the ambient sonnet configuration; representative failures pass when rerun in isolation. Ensure model-alias/config caches and environment overrides are reset between tests so the parallel suite is order-independent.

## Notes

[2026-07-31T13:11:11Z · sase-bn] Verified the inherited-launch regression with SASE_MODEL_ALIAS_OVERRIDES={coder:sonnet}: all 432 tests/llm_provider tests pass after isolation (15 failed before the fix). The post-fix 17-worker non-visual suite had 24,394 passes and no model-alias failures; its sole failure is the unrelated Spark label mismatch tracked in sase-bs. just check passed formatting, keep-sorted, Ruff, mypy, pyscripts, and changelog before the unrelated stale Symvision exemptions tracked in sase-bu; toobig and committed-plan validation also pass. SASE validation's unrelated plan-link failure belongs to active epic sase-bj.

[2026-07-31T13:12:07Z · sase-bn] Verified ambient SASE_MODEL_ALIAS_OVERRIDES isolation: 432 llm_provider tests passed under adversarial coder=sonnet override; full non-visual suite reached 24,394 passes with only unrelated sase-bs failure; just check passed through keep-sorted and was blocked only by separately tracked pre-existing validation issues.

## Lineage

```mermaid
flowchart TD
    n0["sase-bn: Isolate model-alias tests from parallel state leakage [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-bn](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bn/README.md) | [sase-bn](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`90d8c3a`](https://github.com/sase-org/sase/commit/90d8c3ac62dcd0951503f0f5e34032cac8a13700) | test: isolate model alias state between tests | [sase-bn](README.md) | 2026-07-31 09:12:40 EDT |
