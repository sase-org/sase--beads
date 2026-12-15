# Bead: sase-rk — Retire admin\_center\_config\_hub

[Bead Pages](../README.md) / sase-rk

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `admin_center_config_hub`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ri.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ri.4/README.md) · **Size:** small
**Created:** 2026-08-20 14:13:43 EDT · **Closed:** 2026-08-20 16:17:41 EDT

## Flag

- **Key:** `admin_center_config_hub`
- **Remove by date:** `2026-11-18`
- **Remove by release:** `v0.18.0`
- **Due states:** `live`, `soon`, `due`

## Description

Opt-in beta: Config becomes a nested catalog of XPrompts, Snippets, Glossary, Memory, and Misc, and prompt shortcuts open those children inside the Admin Center.

---

\## Feature flag `admin_center_config_hub` · beta

- **On:** The six-section Admin Center and nested Config catalog own XPrompts, Snippets, Glossary, Memory, and Misc, and prompt shortcuts open the matching Config child.
- **Off:** The seven-section Admin Center and standalone prompt-opened Glossary, Memory, and Snippets panels remain available.

**Remove when:** Nested navigation, contextual entry, visual snapshots, and full-suite acceptance checks pass so the enabled route can become unconditional.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-08-20T20:17:41Z · sase-ri.5] Removed admin_center_config_hub: Off branch deleted, nested Config catalog (XPrompts, Snippets, Glossary, Memory, Misc) is unconditional, standalone adapters gone, focused unit/visual goldens updated.

## Lineage

```mermaid
flowchart TD
    n0["sase-rk: Retire admin_center_config_hub [closed]"]
```
