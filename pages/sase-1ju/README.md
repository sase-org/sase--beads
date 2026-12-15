# Bead: sase-1ju — Retire agents\_archive\_view

[Bead Pages](../README.md) / sase-1ju

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `agents_archive_view`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jm.3.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.3.1.1/README.md) · **Size:** small
**Created:** 2026-10-10 20:27:01 EDT · **Closed:** 2026-10-12 12:43:02 EDT

## Flag

- **Key:** `agents_archive_view`
- **Remove by date:** `2027-01-08`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

The Agents tab offers a read-only Archive of local dismissed runs.

---

\## Feature flag `agents_archive_view` · beta

- **On:** The Agents tab offers a read-only Archive of local dismissed runs.
- **Off:** The Inbox and Artifacts Agent pane keep their existing behavior.

**Remove when:** The parent epic has verified all Archive entry, reading, restore, copy, migration, and pane-retirement paths.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-12T16:43:02Z · sase-1jm.8] agents_archive_view beta removed by retire-pane sase-1jm.8: Off branches deleted across archive-view/actions/modals/commands/widgets, On paths unconditional, registry entry and schema block removed. Verified: ruff/mypy clean, archive suites green, feature-flags lint rule 8 satisfied by this close.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ju: Retire agents_archive_view [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:6p--code][1] | Need scope of the Retire agents_archive_view flag bead | 1 |
| read-by | [agent:sase-1jm.8][2] | Need flag bead state for retire-pane | 1 |
| read-by | [agent:sase-1jx.12.1.4--1][3] | confirm flag-bead state behind lint rule-7 failure | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.6p.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.8/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jx.12.1.4.md

<!-- sase:referenced-by:end -->
