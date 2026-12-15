# Bead: sase-1r1 — Retire agent\_hijack

[Bead Pages](../README.md) / sase-1r1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `agent_hijack`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1qz.4` · **Size:** small
**Created:** 2026-11-03 03:33:33 EST · **Closed:** 2026-11-07 04:12:51 EST

## Flag

- **Key:** `agent_hijack`
- **Remove by date:** `2027-02-01`
- **Remove by release:** `v0.20.0`
- **Due states:** `live`, `soon`, `due`

## Description

`,k`, the kill dialog Hijack choice, and `sase agent hijack` can hijack eligible running agents.

---

\## Feature flag `agent_hijack` · beta

- **On:** `,k`, the kill dialog Hijack choice, and `sase agent hijack` can hijack eligible running agents.
- **Off:** Hijack ingress is hidden and `sase agent hijack` refuses; already-hijacked agents still render and stay recoverable.

**Remove when:** The agent_hijack epic land phase passes its end-to-end hijack-and-escalate test.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-11-07T09:12:51Z · sase-1qz.11--1] Removed the agent_hijack disabled path, registry/schema entries, and generated config reference; the focused stop, TUI ingress, and fakey escalation/recovery suite passes (19 tests).

## Lineage

```mermaid
flowchart TD
    n0["sase-1r1: Retire agent_hijack [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1qz.11--1][1] | Need the authorized flag bead state before completing this phase | 2 |
| read-by | [agent:sase-1qz.land][2] | Confirm the agent_hijack flag bead is closed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qz.11.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qz.land/README.md

<!-- sase:referenced-by:end -->
