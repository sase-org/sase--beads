# Bead: sase-1o9 — Collapsed clan-tree PNG intermittently differs before matching recapture

[Bead Pages](../README.md) / sase-1o9

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1nn.8.4.3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nn.8.4.3.land.md) · **Size:** large
**Created:** 2026-10-24 22:13:49 EDT

## Description

Proposed by sase-1nn.8.4.3.3 note 3. Lander read retained ToolRun 21d0c3596ce827bd4d86ddf5bc4ff210, visual run 3ae8e15eb4354f9e81e0eb82beb21731: this node required 2 attempts on the unchanged tree; full check ended clean, 1119 unchanged, no drift. Phase identifies clan_tree_collapsed. One failed first capture and one matching serial recapture; broader rate and root cause unknown. No new lander capture. Diagnose collapse/layout readiness without loosening pixels or overwriting a stable golden.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_clans.py::test_clan_tree_fold_levels_png_snapshots`
- **Repro:** ``

Proposed by sase-1nn.8.4.3.3 note 3. Lander read retained ToolRun 21d0c3596ce827bd4d86ddf5bc4ff210, visual run 3ae8e15eb4354f9e81e0eb82beb21731: this node required 2 attempts on the unchanged tree; full check ended clean, 1119 unchanged, no drift. Phase identifies clan_tree_collapsed. One failed first capture and one matching serial recapture; broader rate and root cause unknown. No new lander capture. Diagnose collapse/layout readiness without loosening pixels or overwriting a stable golden.

## References

- file:explicit:57fd79de8bb8e8659718a4cd

## Lineage

```mermaid
flowchart TD
    n0["sase-1o9: Collapsed clan-tree PNG intermittently differs before matching recapture [ready]"]
```
