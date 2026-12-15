# Bead: sase-zb — Normalize legacy local-only 202608 plan metadata

[Bead Pages](../README.md) / sase-zb

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-z2.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-z2.land.md) · **Size:** medium
**Created:** 2026-09-10 12:43:08 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-z2.4][1] | Phase sase-z2.4 proposed this metadata-normalization follow-up after valid archive backfills were intentionally separated from legacy invalid local plans |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-z2/sase-z2.4.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-z2.4 note #3 during epic landing. The plan-archive doctor currently reports 33 local-only canonical plans under 202608 as unrecoverable because committed-plan validation rejects missing tale size. Determine which files are approved plans versus legitimate drafts, add valid metadata only where warranted, archive/publish approved plans through the supported plan-archive path, and leave intentional drafts classified without manufacturing approval history.

---

\## Bug

- **Location:** `~/.sase/plans/202608/*.md and src/sase/bead/plan_archive_doctor.py reporting`

Run sase bead doctor on athena; observe 33 local-only canonical findings whose detail includes tale-size-missing.

The doctor remains noisy and any genuinely approved plans in this cohort cannot be recovered or published until their metadata and approval status are reconciled.

## Lineage

```mermaid
flowchart TD
    n0["sase-zb: Normalize legacy local-only 202608 plan metadata [closed]"]
```
