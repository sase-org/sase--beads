# Bead: sase-k5 — Migrate @stitch/@patch entry resolution from Python into sase-core

[Bead Pages](../README.md) / sase-k5

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-js.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-js.land.md) · **Size:** large
**Created:** 2026-08-12 11:54:06 EDT · **Closed:** 2026-08-12 13:57:21 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-k6][1] | both are sase-js.4 follow-ups touching the same @stitch/@patch artifact-ref wire subsystem in sase-core; sase-k5 migrates entry resolution (replacing unknown_kind arms) while this task extends the use wire's persisted schema. Coordinate... |
| related | [bead:sase-k7][2] | all three are sase-js.4 follow-ups on the @stitch/@patch artifact-ref subsystem in sase-core: sase-k5 migrates entry resolution, sase-k6 extends the use-wire schema, and this task adds the sha-to-Patch/stitch-number mapping those resolve... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-k6/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-k7/README.md

<!-- sase:links:end -->

## Description

Migrate @stitch / @patch entry resolution from Python into sase-core, replacing the unknown_kind placeholder arms, so the LSP and future frontends share one resolver. Proposed by sase-js.4 (Builtin refs and prompt ref context) during landing of epic sase-js (Artifact reference contract).

## Lineage

```mermaid
flowchart TD
    n0["sase-k5: Migrate @stitch/@patch entry resolution from Python into sase-core [closed]"]
```
