# Bead: sase-bm — Isolate model-alias tests from parallel state leakage

[Bead Pages](../README.md) / sase-bm

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-31 08:41:46 EDT · **Closed:** 2026-07-31 09:22:27 EDT

## Description

Discovered in an unrelated refactor verification run with SASE_PYTEST_EXCLUDE_VISUAL=1 just test. Fourteen llm_provider alias tests failed on the same xdist worker because coder aliases resolved to the ambient sonnet configuration; representative failures pass when rerun in isolation. Ensure model-alias/config caches and environment overrides are reset between tests so the parallel suite is order-independent.

## Lineage

```mermaid
flowchart TD
    n0["sase-bm: Isolate model-alias tests from parallel state leakage [closed]"]
```
