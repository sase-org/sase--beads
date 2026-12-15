# Bead: sase-k7 — Add cheap sha-to-Patch/stitch-number mapping for @stitch ref properties

[Bead Pages](../README.md) / sase-k7

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-js.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-js.land.md) · **Size:** large
**Created:** 2026-08-12 11:57:06 EDT · **Closed:** 2026-08-12 13:57:21 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-k5][1] | all three are sase-js.4 follow-ups on the @stitch/@patch artifact-ref subsystem in sase-core: sase-k5 migrates entry resolution, sase-k6 extends the use-wire schema, and this task adds the sha-to-Patch/stitch-number mapping those resolve... |
| related | [bead:sase-k6][2] | all three are sase-js.4 follow-ups on the @stitch/@patch artifact-ref subsystem in sase-core: sase-k5 migrates entry resolution, sase-k6 extends the use-wire schema, and this task adds the sha-to-Patch/stitch-number mapping those resolve... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-k5/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-k6/README.md

<!-- sase:links:end -->

## Description

Add a cheap sha-to-Patch/stitch-number mapping so @stitch entries can carry the patch and stitch_number properties the epic's §3.4 lists. Proposed by sase-js.4 (Builtin refs and prompt ref context) during landing of epic sase-js (Artifact reference contract).

## Notes

[2026-08-12T15:58:21Z · sase-js.land] RELATED: sase-k5, sase-k6 — all three are sase-js.4 follow-ups on the @stitch/@patch artifact-ref subsystem in sase-core: sase-k5 migrates entry resolution, sase-k6 extends the use-wire schema, and this task adds the sha-to-Patch/stitch-number mapping those resolved entries need for their patch/stitch_number properties. Likely sequencing/dependency overlap worth checking before implementation.

[2026-08-25T21:59:29Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-k5

[2026-08-25T21:59:31Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-k6

## Lineage

```mermaid
flowchart TD
    n0["sase-k7: Add cheap sha-to-Patch/stitch-number mapping for @stitch ref properties [closed]"]
```
