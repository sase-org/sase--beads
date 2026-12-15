# Bead: sase-1cl — Retire bead\_note\_attachments

[Bead Pages](../README.md) / sase-1cl

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `bead_note_attachments`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ck.4.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ck.4.1.1/README.md) · **Size:** small
**Created:** 2026-09-29 12:30:43 EDT · **Closed:** 2026-09-29 23:01:53 EDT

## Flag

- **Key:** `bead_note_attachments`
- **Remove by date:** `2026-12-28`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

@<path> references inside bead note text attach content-addressed file snapshots, and `sase bead attach` is available.

---

\## Feature flag `bead_note_attachments` · beta

- **On:** @<path> references inside bead note text attach content-addressed file snapshots, and `sase bead attach` is available.
- **Off:** Bead note text keeps today's behavior (only a whole-argument @<path> reads text from a file) and `sase bead attach` refuses with an enable hint.

**Remove when:** The bead note attachments epic lands with sharing, image viewing, TUI support, and purge verified on athena.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-30T03:01:53Z · sase-1ck.10] Removed in the sase-1ck.10 ga phase: registry entry and schema block deleted, every Off branch removed with the On branch unconditional (attach/note/close/update/+1, fast path, TUI add-note, help texts), flag-off tests deleted, docs finished. Verified: 83 attachment tests pass, acceptance sweep in scratch store, check_feature_flags rule 8 clears with this close.

## Lineage

```mermaid
flowchart TD
    n0["sase-1cl: Retire bead_note_attachments [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ck.10][1] | Need flag bead scope for ga removal | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ck.10/README.md

<!-- sase:referenced-by:end -->
