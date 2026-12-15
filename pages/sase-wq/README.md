# Bead: sase-wq — Retire commit\_drain\_skips\_imports

[Bead Pages](../README.md) / sase-wq

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `commit_drain_skips_imports`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.kellys_mbp.w` · **Size:** small
**Created:** 2026-09-04 13:09:22 EDT · **Closed:** 2026-09-05 13:19:56 EDT

## Flag

- **Key:** `commit_drain_skips_imports`
- **Remove by date:** `2026-12-03`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

The post-commit agent-hood publication drain publishes the committing agent's hood without running the full-sync import-integration pass; imports happen only in the explicit sase agent sync path.

---

\## Feature flag `commit_drain_skips_imports` · sunset

- **On:** The post-commit agent-hood publication drain publishes the committing agent's hood without running the full-sync import-integration pass; imports happen only in the explicit sase agent sync path.
- **Off:** The post-commit publication drain runs integrate_agent_imports_with_receipts over the whole agents sidecar before publishing, as before.

**Remove when:** Post-commit publications have run with imports skipped long enough to show no missing-foreign-hood regressions, and the pending agents-sync import-leg redesign has settled whether the import leg survives at all.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-05T17:19:56Z · sase-ws.4] Closed with import-engine deletion: the off branch depended on integrate_agent_imports_with_receipts, and commit publication now runs without the removed import integration pass.

## Lineage

```mermaid
flowchart TD
    n0["sase-wq: Retire commit_drain_skips_imports [closed]"]
```
