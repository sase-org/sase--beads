# Bead: sase-1pk — Retire staged\_handoffs

[Bead Pages](../README.md) / sase-1pk

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `staged_handoffs`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1pj.1.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pj.1.1.1/README.md) · **Size:** small
**Created:** 2026-10-28 21:00:08 EDT · **Closed:** 2026-11-03 09:30:38 EST

## Flag

- **Key:** `staged_handoffs`
- **Remove by date:** `2027-01-26`
- **Remove by release:** `v0.20.0`
- **Due states:** `live`, `soon`, `due`

## Description

Stage plan handoffs for host completion instead of killing the runner.

---

\## Feature flag `staged_handoffs` · beta

- **On:** Plan proposals stage a durable handoff record, then the host adopts it after finalizers settle.
- **Off:** Plan proposals write a legacy pending marker and kill the agent runner.

**Remove when:** The parent epic has retired the kill path and its acceptance checks are complete.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-11-03T14:30:38Z · sase-1pj.8.1.7] staged_handoffs Off branch and kill machinery removed; staging is unconditional

## Lineage

```mermaid
flowchart TD
    n0["sase-1pk: Retire staged_handoffs [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.final][1] | Check status and scope of staged_handoffs flag bead | 1 |
| read-by | [agent:sase-1pu.5.1.5.1][2] | Check whether the active staged_handoff epic causally covers this clean-base formatting failure | 1 |
| read-by | [agent:sase-1qz.6.1.1][3] | Need flag bead status for staged_handoffs lint failure | 1 |
| read-by | [agent:sase-1qz.8--5][4] | Need the closed feature flag bead status to verify whether lint failure predates this phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pu.5.1.5.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qz.6.1.1/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qz.8.md

<!-- sase:referenced-by:end -->
