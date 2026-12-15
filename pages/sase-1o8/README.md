# Bead: sase-1o8 — Swarm clan-panel PNG intermittently differs before matching recapture

[Bead Pages](../README.md) / sase-1o8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1nn.8.4.3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nn.8.4.3.land.md) · **Size:** large
**Created:** 2026-10-24 22:13:43 EDT · **Closed:** 2026-11-27 10:10:26 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-x5][1] | Same swarm fixture; new report is a matching-recapture flake, older report describes deterministic stale-golden drift. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-x5/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1nn.8.4.3.3 note 3. Lander read retained ToolRun 21d0c3596ce827bd4d86ddf5bc4ff210, visual run 3ae8e15eb4354f9e81e0eb82beb21731: this node required 2 attempts on the unchanged tree; full check ended clean, 1119 unchanged, no drift. Phase identifies clan_panel_swarm. One failed first capture and one matching serial recapture; broader frequency and root cause unknown. No new lander capture. Distinct from sase-x5's old deterministic keymap/render baseline drift; preserve strict pixels and diagnose readiness.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_clan_panel.py::test_swarm_clan_panel_png_snapshots`
- **Repro:** ``

Proposed by sase-1nn.8.4.3.3 note 3. Lander read retained ToolRun 21d0c3596ce827bd4d86ddf5bc4ff210, visual run 3ae8e15eb4354f9e81e0eb82beb21731: this node required 2 attempts on the unchanged tree; full check ended clean, 1119 unchanged, no drift. Phase identifies clan_panel_swarm. One failed first capture and one matching serial recapture; broader frequency and root cause unknown. No new lander capture. Distinct from sase-x5's old deterministic keymap/render baseline drift; preserve strict pixels and diagnose readiness.

## Notes

[2026-11-27T15:10:26Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: d3b0480636 (2026-11-03, sase-1r2.4 'settle clan-panel snapshots before capture') added wait_for_svg_contains('CLAN') and ('RESEARCH PROMPT:') before the agents_clan_panel_swarm_120x40 capture in test_swarm_clan_panel_png_snapshots, the exact capture the bead names; no later report.

## References

- file:explicit:57fd79de8bb8e8659718a4cd

## Lineage

```mermaid
flowchart TD
    n0["sase-1o8: Swarm clan-panel PNG intermittently differs before matching recapture [closed]"]
```
