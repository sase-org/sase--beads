# Bead: sase-1dg — Retire public\_bead\_attachments

[Bead Pages](../README.md) / sase-1dg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `public_bead_attachments`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1d5.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1d5.3.md) · **Size:** small
**Created:** 2026-09-30 09:06:54 EDT · **Closed:** 2026-09-30 14:54:57 EDT

## Flag

- **Key:** `public_bead_attachments`
- **Remove by date:** `2026-12-29`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Bead note attachments get a SASE audience decision; public ones route to the public attachments sidecar, and -W/--public is accepted.

---

\## Feature flag `public_bead_attachments` · beta

- **On:** Bead note attachments get a SASE audience decision; public ones route to the public attachments sidecar, and -W/--public is accepted.
- **Off:** Attachments are written without a visibility field (private), exactly as before, and -W/--public is refused with an enable hint.

**Remove when:** The public_bead_attachments epic's ga phase lands.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-30T18:54:57Z · sase-1d5.8] Retired with the ga phase (sase-1d5.8): public_bead_attachments off branches deleted, on branches unconditional, registry entry and schema block removed. Verified: tools/check_feature_flags --static passes, attachment audience and repo-init tests pass.

## Lineage

```mermaid
flowchart TD
    n0["sase-1dg: Retire public_bead_attachments [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1cx.7][1] | confirm sase-1dg closure state for unrelated check failure triage | 1 |
| read-by | [agent:sase-1d5.8--1][2] | verify flag bead state for ga close | 1 |
| read-by | [agent:sase-1df.land--1][3] | flag lint failure triage | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1cx.7/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1d5.8.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1df.land.md

<!-- sase:referenced-by:end -->
