# Bead: sase-1jq — macros.md still calls %proc typed launch units beta after typed\_launch\_units retired

[Bead Pages](../README.md) / sase-1jq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jc.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.land/README.md) · **Size:** xsmall
**Created:** 2026-10-10 19:55:58 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1jc][1] | Proposed by every sase-1jc phase (sase-1jc.1 through sase-1jc.12 PROPOSED FOLLOW-UP notes); the epic's auto memory decision skipped this edit |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1jc/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `macros.md`

Epic sase-1jc retired `typed_launch_units` (and every other rollout flag), so typed launch units are no longer beta. In `sase/memory/macros.md`, the directive table row for `%proc:<cmd>` / `%proc::` says "Beta stand-alone process unit", and the paragraph that begins "Beta `%proc` units (`%proc("cmd")`, `%proc(...)::` code form) dispatch natively..." also calls them beta. Drop the "Beta" qualifier from both so the note describes `%proc` (and the `%if::` script-condition form) as always available. Keep every other rule in those lines (queue fields gate dispatch only, never held after dispatch; native dispatch semantics) unchanged, then republish with `sase memory init`.

## Lineage

```mermaid
flowchart TD
    n0["sase-1jq: macros.md still calls %proc typed launch units beta after typed_launch_units retired [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jc.land][1] | Verify the memory follow-up task's links and status after a timed-out link command | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.land/README.md

<!-- sase:referenced-by:end -->
