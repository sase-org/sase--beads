# Bead: sase-1dv — Retire memory\_history

[Bead Pages](../README.md) / sase-1dv

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `memory_history`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1dr.6` · **Size:** small
**Created:** 2026-10-01 03:09:45 EDT · **Closed:** 2026-10-01 12:30:19 EDT

## Flag

- **Key:** `memory_history`
- **Remove by date:** `2026-12-30`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Memory and instruction pager sections receive history, TTY history defaults to the pager, and later panel consumers may expose history.

---

\## Feature flag `memory_history` · beta

- **On:** Memory and instruction pager sections receive history, TTY history defaults to the pager, and later panel consumers may expose history.
- **Off:** Ordinary pager behavior with text TTY default, explicit pager rejection, and no panel history.

**Remove when:** The epic remaining feature phases and end-to-end verification have passed.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-01T16:30:19Z · sase-1dr.12] Registry entry removed; off branches deleted and on branches unconditional in launch change (pager provider, CLI default, Memory panel H/C/History row, help, footer, parser help, schema, docs); tests collapsed to single-state; cli_spec.json regenerated

## Lineage

```mermaid
flowchart TD
    n0["sase-1dv: Retire memory_history [closed]"]
```
