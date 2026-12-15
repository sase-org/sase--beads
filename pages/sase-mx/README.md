# Bead: sase-mx — Repair Models-panel jump PNG monkeypatch after provider-state split

[Bead Pages](../README.md) / sase-mx

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-mf.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-mf.land.md) · **Size:** small
**Created:** 2026-08-16 01:08:00 EDT · **Closed:** 2026-08-16 01:48:39 EDT

## Description

Proposed by phase sase-mf.4 and independently reproduced by land agent on current master 3c3909c31: all three nodes in tests/ace/tui/visual/test_ace_png_snapshots_models_panel_jump.py fail before rendering because _patch_alias_views monkeypatches models_panel_providers.build_alias_views, removed by de83c802d when provider state moved to models_panel_provider_state.py. Repoint the stale test seam to the owning module, preserve deterministic AliasView fixtures, and verify the three PNG snapshots plus the Models-panel visual suite. This is unrelated to sase-mf's alias migration; it is fallout from the concurrent module split.

## Notes

[2026-08-16T05:48:39Z · sase-mf.land] Duplicate: sase-mf.land created sase-mw and sase-mx 14 seconds apart from the same phase sase-mf.4 proposal, with identical titles and descriptions (stale models_panel_providers.build_alias_views monkeypatch in test_ace_png_snapshots_models_panel_jump.py after de83c802d). Keeping sase-mw (ready) as the single tracker; verified on master 3a783a411 that all three jump nodes still fail with AttributeError, so the work is real and remains open under sase-mw.

## Lineage

```mermaid
flowchart TD
    n0["sase-mx: Repair Models-panel jump PNG monkeypatch after provider-state split [closed]"]
```
