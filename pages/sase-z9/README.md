# Bead: sase-z9 — Retire completion\_managed\_install\_recipe

[Bead Pages](../README.md) / sase-z9

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `completion_managed_install_recipe`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-z8.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-z8.2/README.md) · **Size:** small
**Created:** 2026-09-10 10:39:15 EDT · **Closed:** 2026-09-11 17:35:42 EDT

## Flag

- **Key:** `completion_managed_install_recipe`
- **Remove by date:** `2026-12-09`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Deploy chezmoi completion as an apply-time installer recipe instead of frozen generated scripts.

---

\## Feature flag `completion_managed_install_recipe` · sunset

- **On:** completion deploy-chezmoi writes an apply-time chezmoi recipe that migrates legacy managed snapshots and regenerates completions from the installed SASE CLI.
- **Off:** completion deploy-chezmoi writes the legacy frozen generated scripts and chezmoi-owned stamp snapshots.

**Remove when:** Supported managed deployments have migrated to local stamps and no review or rollout depends on the snapshot exporter.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Lineage

```mermaid
flowchart TD
    n0["sase-z9: Retire completion_managed_install_recipe [closed]"]
```
