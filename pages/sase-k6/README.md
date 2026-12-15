# Bead: sase-k6 — Extend artifact-ref use wire to schema 2 with the §3.7 field set

[Bead Pages](../README.md) / sase-k6

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-js.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-js.land.md) · **Size:** large
**Created:** 2026-08-12 11:55:45 EDT · **Closed:** 2026-08-12 13:57:21 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-k5][1] | both are sase-js.4 follow-ups touching the same @stitch/@patch artifact-ref wire subsystem in sase-core; sase-k5 migrates entry resolution (replacing unknown_kind arms) while this task extends the use wire's persisted schema. Coordinate... |
| related | [bead:sase-k7][2] | all three are sase-js.4 follow-ups on the @stitch/@patch artifact-ref subsystem in sase-core: sase-k5 migrates entry resolution, sase-k6 extends the use-wire schema, and this task adds the sha-to-Patch/stitch-number mapping those resolve... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-k5/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-k7/README.md

<!-- sase:links:end -->

## Description

Extend the artifact-ref use wire to schema 2 with the epic's §3.7 field set (span, project, provider, origin, properties, captured_revision, captured_digest); schema 1 only persists a subset today. Proposed by sase-js.4 (Builtin refs and prompt ref context) during landing of epic sase-js (Artifact reference contract).

## Notes

[2026-08-12T15:56:36Z · sase-js.land] RELATED: sase-k5 — both are sase-js.4 follow-ups touching the same @stitch/@patch artifact-ref wire subsystem in sase-core; sase-k5 migrates entry resolution (replacing unknown_kind arms) while this task extends the use wire's persisted schema. Coordinate to avoid rework/collision in the same wire types.

[2026-08-25T21:59:28Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-k5

## Lineage

```mermaid
flowchart TD
    n0["sase-k6: Extend artifact-ref use wire to schema 2 with the §3.7 field set [closed]"]
```
