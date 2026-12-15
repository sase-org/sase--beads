# Bead: sase-1ie — plugins/inventory.py ENTRY\_POINT\_GROUPS lists retired sase\_xprompts and omits sase\_macros and sase\_pager\_history

[Bead Pages](../README.md) / sase-1ie

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.0n.final` · **Size:** small
**Created:** 2026-10-08 14:27:11 EDT · **Closed:** 2026-10-26 13:49:14 EDT

## Description

\## Bug

- **Location:** `src/sase/plugins/inventory.py:ENTRY_POINT_GROUPS`

Root cause: the static `ENTRY_POINT_GROUPS` tuple in `src/sase/plugins/inventory.py` was never updated after the xprompt→macro rename or the pager-history provider seam. It still lists the retired `sase_xprompts` group and omits the canonical `sase_macros` group (`legacy_xprompt_syntax.CANONICAL_PLUGIN_GROUP`) and `sase_pager_history` (`src/sase/pager/history/provider.py:_ENTRY_POINT_GROUP`).

Repro at sase 88f1046931, from sase's uv-tool Python:

\```
python -I -c "import importlib.metadata as m; from sase.plugins.inventory import ENTRY_POINT_GROUPS; d=m.distribution('sase-research-artifacts'); print(sorted({ep.group for ep in d.entry_points if ep.group.startswith('sase_')} - set(ENTRY_POINT_GROUPS)))"
\# -> ['sase_macros']
\```

sase-research-artifacts contributes `sase_macros` entry points that the inventory never reports.

Fix: add `sase_macros` (a resource group) and `sase_pager_history`, and retire or flag-gate `sase_xprompts` consistent with `legacy_xprompt_syntax`. Update `RESOURCE_ENTRY_POINT_GROUPS` and any tests that pin the tuple. If the sase_commands plugin-command group from the research below lands first, add it here too.


Capability columns in sase plugin list / sase version and doctor resource inventory omit macro and pager-history contributions (e.g. sase-research-artifacts' sase_macros), and installed detection for a non-sase-* macro-only distribution must fall back to uv-receipt heuristics. Low severity, but it is also where the proposed sase_commands group must be registered.

## Notes

[2026-10-26T17:49:14Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Fixed by 3b3d876911 (2026-10-09): src/sase/plugins/inventory.py ENTRY_POINT_GROUPS now lists sase_macros, sase_pager_history and sase_commands and no longer lists sase_xprompts.

## References

- file:explicit:a0a4bcc6f28bb7eb554de1cb

## Lineage

```mermaid
flowchart TD
    n0["sase-1ie: plugins/inventory.py ENTRY_POINT_GROUPS lists retired sase_xprompts and omits sase_macros and sase_pager_history [closed]"]
```
