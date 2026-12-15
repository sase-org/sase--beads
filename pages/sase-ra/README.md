# Bead: sase-ra — Move Patch query bar to the pane-top layout slot

[Bead Pages](../README.md) / sase-ra

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-qy.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-qy.land/README.md) · **Size:** medium
**Created:** 2026-08-19 22:06:34 EDT · **Closed:** 2026-08-24 13:26:54 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-qy][1] | epic that documented Patch's bar in the detail column as the single layout-order exception in docs/artifacts_pane_visual_grammar.md. |
| related | [bead:sase-qy.4][2] | phase that proposed this as the remaining layout-order exception after the always-on query-bar grammar shipped. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-qy/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-qy/sase-qy.4.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Move `PatchFilterBar` from the top of the Patch detail column to the shared
pane-top query-bar slot that every other FILTER_SESSION Artifacts pane now
uses.

Today `ArtifactsPatchesPane` is a `Horizontal`, so the always-on query bar
lives in the detail column. That is the single documented exception in
`docs/artifacts_pane_visual_grammar.md` (Patch's contract-in/spec-out
asymmetry). Relocating it makes the layout order uniform: query bar, then
identity/scope, then content.

The change will shift PNG goldens across otherwise-unrelated suites (Agents,
AXE, Config Center all screenshot the default Patch view). Update those
goldens with scoped `just test-visual -- <node> --sase-update-visual-snapshots`
only; never `just test-visual-update` (sase-lo).

PROPOSED BY: phase bead sase-qy.4 (epic sase-qy, Always-on query bar across
every Artifacts sub-tab). The epic plan named this as explicit follow-up so
the remaining layout inconsistency is tracked rather than forgotten.

---

\## Feature proposal

Move PatchFilterBar from the Patch detail column to the shared pane-top query-bar slot so every FILTER_SESSION Artifacts pane uses the same layout order.

Relocating Patch's bar was explicitly out of epic sase-qy because it would shift PNG goldens across unrelated suites (Agents, AXE, Config Center screenshot the default Patch view) for no behavioral gain. The visual grammar records it as the single layout-order exception and names relocating it as separate work.

## Notes

[2026-08-20T02:08:17Z · sase-qy.land] RELATED: sase-qy.4 — phase that proposed this as the remaining layout-order exception after the always-on query-bar grammar shipped.

[2026-08-20T02:08:32Z · sase-qy.land] RELATED: sase-qy — epic that documented Patch's bar in the detail column as the single layout-order exception in docs/artifacts_pane_visual_grammar.md.

[2026-08-25T22:05:10Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-qy.4

[2026-08-25T22:05:12Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-qy

## Lineage

```mermaid
flowchart TD
    n0["sase-ra: Move Patch query bar to the pane-top layout slot [closed]"]
```
