# Bead: sase-1jn — just check fails at lint (symvision): dead private \_\_getattr\_\_ in query\_profile profiles \_\_init\_\_

[Bead Pages](../README.md) / sase-1jn

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.69` · **Size:** small
**Created:** 2026-10-10 13:52:03 EDT · **Closed:** 2026-10-10 16:32:55 EDT

## Description

\## Bug

- **Location:** `src/sase/ace/query_profile/profiles/__init__.py::__getattr__`

Run just _lint-symvision on a clean tree; it reports 'Private functions/classes must be used in the file where they are defined: __getattr__ in src/sase/ace/query_profile/profiles/__init__.py'. Reproduced on the untouched base via git stash, so it is not caused by current work.

Blocks just check (and sase tool run check) from going green for any agent working in this checkout.

## Notes

[2026-10-10T20:32:55Z · sase-1jm.2.1.land] Verified fixed on master 2c9f761210: the lazy __getattr__ export came from sase-1jm.2.1.4 (18f53d3e57, profile-token) and 8fdf12a8a8 (sase-1jc.8) added __dir__ plus the _PEP562_HOOKS tuple; just _lint-symvision no longer reports src/sase/ace/query_profile/profiles/__init__.py. Closed by the sase-1jm.2.1 land agent.

## Lineage

```mermaid
flowchart TD
    n0["sase-1jn: just check fails at lint (symvision): dead private __getattr__ in query_profile profiles __init__ [closed]"]
```
