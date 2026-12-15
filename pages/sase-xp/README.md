# Bead: sase-xp — Retire remote\_dispatch

[Bead Pages](../README.md) / sase-xp

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `remote_dispatch`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-xe.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-xe.7.md) · **Size:** small
**Created:** 2026-09-06 16:32:14 EDT · **Closed:** 2026-09-07 18:01:07 EDT

## Flag

- **Key:** `remote_dispatch`
- **Remove by date:** `2026-12-05`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Beta gate for configured dispatch provider activation.

---

\## Feature flag `remote_dispatch` · beta

- **On:** Configured dispatch providers may be activated through the dispatch runtime.
- **Off:** Dispatch provider execution stays inert while local behavior is unchanged.

**Remove when:** The remote-dispatch epic reaches its fleet-wide acceptance phase.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-07T22:01:07Z · sase-xe.land] Flag remote_dispatch was removed by the sase-xe.15 acceptance commit ac1ba1be9 (Off branch deleted, On branch unconditional, registry entry removed). Verified by the sase-xe land agent on 2026-09-07: grep finds no remote_dispatch reference anywhere in src/ or tests/, and src/sase/feature_flags/registry.py has no entry. This close was owed by that change and is recorded now during epic landing.

## Lineage

```mermaid
flowchart TD
    n0["sase-xp: Retire remote_dispatch [closed]"]
```
