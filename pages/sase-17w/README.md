# Bead: sase-17w — Retire tool\_handoff

[Bead Pages](../README.md) / sase-17w

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `tool_handoff`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17p.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-17p.2.md) · **Size:** small
**Created:** 2026-09-24 11:20:38 EDT · **Closed:** 2026-09-24 15:26:17 EDT

## Flag

- **Key:** `tool_handoff`
- **Remove by date:** `2026-12-23`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

sase tool run -H hands a run off to a durable proc, and monitor starts reserve their ToolRun.

---

\## Feature flag `tool_handoff` · beta

- **On:** sase tool run -H hands a run off to a durable proc, and monitor starts reserve their ToolRun.
- **Off:** -H is refused with a one-line message naming the flag, and monitor starts keep E1.5 wrapping.

**Remove when:** the E2 epic (sase-17p) lands with the ToolRun smoke hand-off fault matrix green.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-24T19:26:17Z · sase-17p.6] tool_handoff removed in the E2 acceptance change: Off branches deleted, On branches unconditional (sase tool run -H, monitor-start reservation), registry entry + generated schema block dropped, both-state test scaffolding removed. Verified: just _lint-flags exit 0, flag test suites pass (177), -H works without the flag.

## Lineage

```mermaid
flowchart TD
    n0["sase-17w: Retire tool_handoff [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-17p.6][1] | flag bead status | 1 |
| read-by | [agent:sase-17p.land][2] | Land sase-17p: check status of bead related to the epic | 1 |
| read-by | [agent:sase-17y.4][3] | pin-regression needs to confirm flag bead renumber | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17p.6/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17p.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17y.4/README.md

<!-- sase:referenced-by:end -->
