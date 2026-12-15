# Bead: sase-bs — Align Spark model-completion provider label

[Bead Pages](../README.md) / sase-bs

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-31 09:02:17 EDT · **Closed:** 2026-07-31 09:36:34 EDT

## Description

Discovered while verifying sase-bn. tests/test_xprompt_model_completion.py::test_model_completion_catalog_reflects_real_builtin_model_metadata fails both in the 22-worker non-visual suite and in isolation: the catalog renders 'codex (gpt53spark)' while the test expects 'Codex (gpt53spark)'. Determine whether registry metadata or the assertion owns provider-label capitalization, then make them consistent.

## Lineage

```mermaid
flowchart TD
    n0["sase-bs: Align Spark model-completion provider label [closed]"]
```
