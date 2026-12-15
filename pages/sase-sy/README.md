# Bead: sase-sy — Retire memory\_webs

[Bead Pages](../README.md) / sase-sy

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `memory_webs`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-sq.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-sq.2.md) · **Size:** small
**Created:** 2026-08-24 12:57:49 EDT · **Closed:** 2026-08-24 17:54:11 EDT

## Flag

- **Key:** `memory_webs`
- **Remove by date:** `2026-11-22`
- **Remove by release:** `v0.18.0`
- **Due states:** `live`, `soon`, `due`

## Description

Beta gate for provider-backed memory webs and managed strand rosters.

---

\## Feature flag `memory_webs` · beta

- **On:** Memory init and doctor discover provider-backed memory webs, validate strand descriptors, and update managed strand rosters.
- **Off:** Memory notes with web metadata stay ordinary flat memory notes, strand directories are ignored, and no roster edits are planned.

**Remove when:** Memory-web validation, roster rendering, and strand lookup have soaked across project and home memory roots without blocking normal memory init.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-08-24T21:54:11Z · sase-sq.5--3] memory_webs flag removed: deleted from src/sase/feature_flags/registry.py and src/sase/config/sase.schema.json, and removed every call site (src/sase/memory/web/feature.py deleted; __init__.py, read_context.py, cli_list.py, root_planning.py, checks_config_memory_webs.py, memory_panel_catalog.py, init_memory_handler.py updated) with matching test coverage across ~9 test files. Verified via just check (full suite, exit 0).

## Lineage

```mermaid
flowchart TD
    n0["sase-sy: Retire memory_webs [closed]"]
```
