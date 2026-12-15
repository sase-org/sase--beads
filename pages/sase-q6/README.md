# Bead: sase-q6 — test\_kind\_mismatch\_when\_default\_disagrees\_with\_kind: demo\_flag() test helper doesn't accept 'default' kwarg

[Bead Pages](../README.md) / sase-q6

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.06j.f0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.06j.f0.md) · **Size:** small
**Created:** 2026-08-18 16:22:48 EDT · **Closed:** 2026-08-20 14:29:06 EDT

## Description

just test-scoped fails: tests/feature_flags/test_integrity.py::test_kind_mismatch_when_default_disagrees_with_kind raises TypeError: demo_flag() got an unexpected keyword argument 'default'. The test calls demo_flag('demo_flag', kind='beta', default=True) but the demo_flag() test helper's signature does not have a default parameter -- looks like the helper's signature and this call site drifted apart. Confirmed pre-existing on master (d6f88f7b9) via git stash + direct pytest invocation, unrelated to any in-flight change.

---

\## CI failure

- **Node:** `tests/feature_flags/test_integrity.py::test_kind_mismatch_when_default_disagrees_with_kind`

TypeError from a keyword-argument signature mismatch is deterministic, not timing/environment sensitive; reproduced twice (once under just test-scoped's parallel run, once via direct isolated pytest invocation) with the identical traceback.

## Notes

[2026-08-20T18:29:06Z · 08u] Verified on clean master b7bdd3185 that the reported pytest node no longer exists. Commit 2b2c5edef removed test_kind_mismatch_when_default_disagrees_with_kind as part of the breaking flag-bead redesign, and FeatureFlagDefinition no longer has the obsolete default field that caused the demo_flag helper mismatch. This is not a skipped failing test: the contract under test was intentionally removed, so adding a default parameter to the helper would resurrect dead behavior.

## Lineage

```mermaid
flowchart TD
    n0["sase-q6: test_kind_mismatch_when_default_disagrees_with_kind: demo_flag() test helper doesn't accept 'default' kwarg [closed]"]
```
