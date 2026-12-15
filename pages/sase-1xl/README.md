# Bead: sase-1xl — Make same-plan waits on a %dispatch producer resolve at settlement

[Bead Pages](../README.md) / sase-1xl

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xe.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.land.md) · **Size:** large
**Created:** 2026-12-12 20:56:49 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-11k][1] | Extends settlement-time waits to producers on another machine. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-11k/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

A same-plan wait on a unit dispatched to another machine still resolves at launch, because the launching machine has no terminal record for that agent. Feed the remote receipt or fleet state into admission as a logical wait fact, then drop the launched_remotely exception in sase-core admission.rs and in docs/reference/macros/directive-syntax.md.

The sase-1xe plan told the phase to keep and document the launch-time behavior for remote producers.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xl: Make same-plan waits on a %dispatch producer resolve at settlement [ready]"]
```
