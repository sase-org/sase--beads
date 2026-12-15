# Bead: sase-bz — Remove stale Symvision exemptions for closed sase-bj.3

[Bead Pages](../README.md) / sase-bz

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-31 09:29:54 EDT · **Closed:** 2026-07-31 09:37:51 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-o7][1] | the six earlier instances, all closed. Read a couple before designing the fix: they show the entries are always removed correctly once someone looks, so the defect is purely one of WHEN the cleanup happens, not of how hard it is. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o7/README.md

<!-- sase:links:end -->

## Description

Discovered while verifying sase-bt. just check fails because Justfile still passes epic-symbol exemptions sase-bj.3(CommitMessagePolicy) and sase-bj.3(CommitSubject), but sase-bj.3 is closed. Remove the stale entries, clean up any now-unused symbols as Symvision directs, and rerun just check. The same issue was independently noted as proposed follow-up work on active epic phases sase-bv.1 and sase-bv.4, but no standalone task bead existed.

## Lineage

```mermaid
flowchart TD
    n0["sase-bz: Remove stale Symvision exemptions for closed sase-bj.3 [closed]"]
```
