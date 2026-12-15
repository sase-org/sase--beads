# Bead: sase-jl — sase xprompt show /name normalizes a pasted skill reference like #name instead of resolving via skill\_name

[Bead Pages](../README.md) / sase-jl

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.xr](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.xr/README.md) · **Size:** small
**Created:** 2026-08-11 06:21:14 EDT · **Closed:** 2026-08-12 08:03:36 EDT

## Description

src/sase/xprompt/cli_show_resolve.py normalize_show_name treats a pasted '/name' copied reference identically to '#name', so 'sase xprompt show /sase_plan' reports 'unknown xprompt' instead of resolving through skill_name. This is pre-existing behavior pinned by tests/xprompt/test_cli_show_resolve.py::test_normalize_show_name, not a regression, but epic sase-hb made '#skills/foo' and '/foo' deliberately distinct namespaces, so the show surface is now inconsistent with the documented skill_name contract: the one string a user is most likely to copy out of an agent session is the one 'sase xprompt show' cannot resolve. Reported as a PROPOSED FOLLOW-UP by phase sase-hb.5; that epic was closed 2026-08-11 with this recorded as unresolved residue. SCOPE: resolve a leading '/name' through skill_name lookup, update the pinned test, and update the CLI help.

## Notes

[2026-08-12T12:03:36Z · yb] Backlog triage (owner-requested seven-bead cut, 2026-08-12): confirmed still live at HEAD 62951abcb -- src/sase/xprompt/cli_show_resolve.py:69 strips a leading '/' exactly like '#', so 'sase xprompt show /sase_plan' still misses the skill_name path. Real inconsistency with the namespaces epic sase-hb established, but it costs one retyped character and blocks nothing. Reopen with a +1 if the show surface keeps tripping people up.

## Lineage

```mermaid
flowchart TD
    n0["sase-jl: sase xprompt show /name normalizes a pasted skill reference like #name instead of resolving via skill_name [closed]"]
```
