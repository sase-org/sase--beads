# Bead: sase-10k — just check feature-flag gate hits pager circular import while listing flag beads

[Bead Pages](../README.md) / sase-10k

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-5c.disk\_footprint.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5c.disk_footprint.0/README.md) · **Size:** large
**Created:** 2026-09-14 00:00:20 EDT · **Closed:** 2026-09-14 01:47:33 EDT

## Description

During disk_footprint module-splitting verification, just check passed fmt, keep-sorted, ruff, and mypy, then failed deterministically at lint (feature flags). Re-running just check reproduced the same failure: tools/check_feature_flags invokes BD_COMMAND=tools/sase_bead to list flag beads, and .venv/bin/sase bead imports sase.pager while it is partially initialized, ending with ImportError: cannot import name 'PagerDocument' from partially initialized module 'sase.pager'. This is unrelated to the disk_footprint diff, whose focused test passes.

---

\## CI failure

- **Node:** `just _lint-flags`

The same just check feature-flag gate failed twice on the same tree with the same deterministic ImportError before any pytest lane; this is a lint/import-cycle failure, not an intermittent test.

## Notes

[2026-09-14T05:47:33Z · sase-zt.6.5.4.land] Fixed on main by 74d532a22d (sase-zt.6.5.4.3): _metadata_pager.py now imports PagerDocument from sase.pager.document and defers PagerScreen and the hints-package imports to call time, breaking the sase.pager -> pager/_labels -> ace actions -> _metadata_pager -> sase.pager cycle introduced by a59ded7669. Also independently reported as sase-zt.6.5.4.2 PROPOSED FOLLOW-UP #1. Verified by the sase-zt.6.5.4 land agent at 74d532a22d after just install: .venv/bin/python -c "import sase.pager" succeeds, just _lint-flags exits 0, and tests/pager/test_refresh_provider.py passes. All +1 reproductions were at 2863ed2f19/4cd297ada2, before the fix.

## +1 Evidence

> **+1** by `toobig-5c.commit_repair.0` · 2026-09-14 01:05:13 EDT
> **Observed since:** 2026-09-14 00:47:14 EDT
>
> Independent reproduction during commit_repair module-splitting verification at 2863ed2f19a2431baeff25cca3f943f44e3e81c8: just check again passed fmt, keep-sorted, ruff, and mypy, then failed at lint (feature flags) because tools/check_feature_flags invoked tools/sase_bead and hit ImportError importing PagerDocument from partially initialized sase.pager. My diff only moves src/sase/finalizers/commit_repair.py internals into helper modules.

> **+1** by `toobig-5c.continuation_budget.0` · 2026-09-14 01:31:59 EDT
> **Observed since:** 2026-09-14 01:13:05 EDT
>
> Independent reproduction during continuation_budget.py module-splitting verification at 4cd297ada2: just check passed fmt, ruff, and mypy, then failed at lint (feature flags) with the same ImportError importing PagerDocument from partially initialized sase.pager. Verified via git stash that this reproduces identically on unmodified master (no continuation_budget changes applied), and persists after a fresh 'just install'. My diff only splits src/sase/llm_provider/continuation_budget.py into sibling request/projection/decision/persistence modules.

## Lineage

```mermaid
flowchart TD
    n0["sase-10k: just check feature-flag gate hits pager circular import while listing flag beads [closed]"]
```
