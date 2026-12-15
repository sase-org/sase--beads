# Bead: sase-1hq — Retire plan\_decisions

[Bead Pages](../README.md) / sase-1hq

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `plan_decisions`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1hi.3` · **Size:** small
**Created:** 2026-10-07 22:56:17 EDT · **Closed:** 2026-10-08 04:30:37 EDT

## Flag

- **Key:** `plan_decisions`
- **Remove by date:** `2027-01-05`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Plan validate, propose, and the plan gate compile, resolve, freeze, and stamp Plan Decisions.

---

\## Feature flag `plan_decisions` · beta

- **On:** Plan validate, propose, and the plan gate compile, resolve, freeze, and stamp Plan Decisions.
- **Off:** Validate and propose reject a plan that contains decisions: with decisions-disabled, the schema table and --explain hide decision rows, and the plan gate adds no decision properties.

**Remove when:** Epic sase-1hi's policy phase deletes the Off branch and makes Plan Decisions unconditional.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-08T08:30:37Z · sase-1hi.9] plan_decisions Off branch deleted and On branch made unconditional in the sase-1hi.9 policy change; registry entry and schema block removed

## Lineage

```mermaid
flowchart TD
    n0["sase-1hq: Retire plan_decisions [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1hi.9][1] | need flag bead for plan_decisions removal | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hi.9/README.md

<!-- sase:referenced-by:end -->
