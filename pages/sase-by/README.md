# Bead: sase-by — Stale symvision --epic-symbol whitelist entries for closed bead sase-bj.3 fail just lint

[Bead Pages](../README.md) / sase-by

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-31 09:19:30 EDT · **Closed:** 2026-07-31 09:25:36 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-o7][1] | the six earlier instances, all closed. Read a couple before designing the fix: they show the entries are always removed correctly once someone looks, so the defect is purely one of WHEN the cleanup happens, not of how hard it is. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o7/README.md

<!-- sase:links:end -->

## Description

just lint (the symvision stage in the Justfile around line 273-274) fails with: 'Error: --epic-symbol sase-bj.3(CommitMessagePolicy): bead sase-bj.3 is closed. Remove this stale --epic-symbol entry and clean up the symbol.' and the same for CommitSubject. Per sase/memory/symvision.md, epic-symbol whitelist entries are meant to be self-cleaning once their bead closes/lands -- the CommitMessagePolicy and CommitSubject symbols need to either gain a real non-test consumer now that sase-bj.3 has closed, or be deleted along with their now-stale --epic-symbol Justfile entries. This blocks just lint/just check in every workspace until fixed. Noticed while implementing an unrelated plan (epic_prompt_link_race); did not investigate or fix because the owning epic (sase-bj, 'Reject non-conventional commit subjects in sase commit') still has an actively-running phase (sase-bj.4) as of 2026-07-31 09:xx, so touching the same symbols/Justfile entries concurrently risked conflicting with that in-flight work.

## Lineage

```mermaid
flowchart TD
    n0["sase-by: Stale symvision --epic-symbol whitelist entries for closed bead sase-bj.3 fail just lint [closed]"]
```
