# Bead: sase-1ix — TUI Beads no-change refresh is linear in active rows: 133 ms at 8x vs the 100 ms sase-1h8 A1 ceiling

[Bead Pages](../README.md) / sase-1ix

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1h8.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1h8.land.md) · **Size:** large
**Created:** 2026-10-09 06:02:26 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1h8.14][1] | A1 perf-gate miss recorded by the sase-1h8 history-independence gate; drop this criterion from the bead-perf-scale-gate --gate-allow list when fixed |
| related | [bead:sase-1iw][2] | Both misses are active-set scaling in the synthetic k-x corpus rather than closed-history replay |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1h8/sase-1h8.14.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1iw/README.md

<!-- sase:links:end -->

## Description

The TUI Beads pane's no-change refresh (cached-snapshot `previous=` path of
`load_beads_snapshot`) still costs time linear in active rows. It misses epic
sase-1h8's `abs:tui-nochange` criterion: medians are 15.6/32/64/133 ms at 1x/2x/4x/8x,
against a < 100 ms ceiling.

Proposed by phase bead sase-1h8.14 (perf gate, PROPOSED FOLLOW-UP note #5); routed here
by the sase-1h8 land agent. sase-1h8.6 already removed the O(epics x issues) grouping
and the forced auto-refresh reloads. With an unchanged fingerprint, a tick does no store
read. The remaining cost is per active row on the no-change path. sase-1h8.14 suggests
row virtualization.

The synthetic corpus multiplies the active set with scale (561 non-closed at 1x, 4,196
at 8x), so this is active-set scaling. Root cause not yet pinned: profile the
`tui_cached` op to see whether the per-row cost is snapshot reconstruction, grouping,
or widget work. Then make the no-change path O(1) (reuse the previous snapshot object
when the fingerprint key matches) or virtualize rows. Drop `abs:tui-nochange` from the
`bead-perf-scale-gate` `--gate-allow` list when it passes. Read sase memory `tui.md`
before changing TUI hot paths.

---

\## Bug

- **Location:** `src/sase/ace/tui/widgets/artifacts/beads_data.py load_beads_snapshot (previous= path) and the Beads pane refresh`

.venv/bin/python tests/perf/bench_bead_scale.py --scale 1 --scale 2 --scale 4 --scale 8 --runs 5 --only tui_cached --check-gate


With the Beads pane visible, every 10 s auto-refresh tick on a large store spends
>100 ms on the TUI side even when nothing changed. That cost grows with the active set.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ix: TUI Beads no-change refresh is linear in active rows: 133 ms at 8x vs the 100 ms sase-1h8 A1 ceiling [ready]"]
```
