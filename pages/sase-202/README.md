# Bead: sase-202 — Correct stale Macro and Footprint controls in the handwritten Statistics examples

[Bead Pages](../README.md) / sase-202

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zv.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zv.land/README.md) · **Size:** small
**Created:** 2026-12-17 22:05:16 EST

## Description

Proposed by the sase-1zv lander while auditing sase-1zv.4. The handwritten control lists still describe keys from before Footprint. Update the Macro key and bracket spellings in the telemetry table and YAML and the global controls example, and avoid claiming a partial example lists all bindings. Cross-check nearby Footprint instructions in admin-center.md, global-controls.md and footprint.md against the actual Group chip, g lens cycle and Overview-only tile targets. Keep the runtime keymaps intact. The new picker example for cold belongs to the sase-1zv landing tale. Verify the snippets load without warnings, compare to generated keymaps, and check the docs.

---

\## Bug

- **Location:** `docs/contribute/telemetry.md and docs/reference/tui/global-controls.md, Statistics keymaps and Footprint control prose`

Parse each YAML block containing focus_macro with yaml.safe_load and pass its ace mapping to sase.ace.tui.keymaps.load_keymap_registry. Both warn because x collides with cut_feature and revert to m. The telemetry snippet also rejects literal brackets. Compare the same lines at 108bd4a106 with src/sase/default_config.yml. The Statistics registry includes Footprint groupings and statistics_pane_actions_views.on_click only routes tiles in Overview.

Copying the examples silently changes the effective shortcuts after warnings, and the written controls misdirect Macro and Footprint users.

## References

- file:explicit:8261553c7d9e4394a33b2352

## Lineage

```mermaid
flowchart TD
    n0["sase-202: Correct stale Macro and Footprint controls in the handwritten Statistics examples [open]"]
```
