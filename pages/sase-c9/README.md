# Bead: sase-c9 — Reconcile Codex provider-label casing in model completion metadata

[Bead Pages](../README.md) / sase-c9

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-31 10:14:52 EDT · **Closed:** 2026-07-31 10:19:19 EDT

## Description

PROPOSED FOLLOW-UP from sase-bj.2, sase-bj.3, and sase-bj.4: tests/test_xprompt_model_completion.py::test_model_completion_catalog_reflects_real_builtin_model_metadata currently gets codex (gpt53spark) while expectation is Codex (gpt53spark). Model completion and Models-panel visual tests pass. Task should choose a human-facing provider-label casing contract (e.g., preserve brand case or standardize canonical casing), update catalog rendering and related metadata/tests coherently, and avoid weakening the assertion.

## Lineage

```mermaid
flowchart TD
    n0["sase-c9: Reconcile Codex provider-label casing in model completion metadata [closed]"]
```
