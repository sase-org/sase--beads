# Bead: sase-1bh — node\_finder\_i\_hidden PNG golden captures nondeterministically (4 distinct hashes across verify samples)

[Bead Pages](../README.md) / sase-1bh

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1b1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1b1.land.md) · **Size:** large
**Created:** 2026-09-27 14:48:21 EDT · **Closed:** 2026-10-30 04:43:23 EDT

## Description

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_node_finder.py::test_node_finder_i_hidden_png_snapshot`
- **Repro:** `just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_agents_node_finder.py::test_node_finder_i_hidden_png_snapshot`

Proposed by sase-1b1.4 note #4 (epic sase-1b1 chrome phase). While regenerating about 174 deck goldens, that phase saw node_finder_i_hidden produce 4 distinct PNG hashes across the fix-tui-screenshots verify samples on an unchanged tree. It left the golden untouched and stash-verified the instability on its clean base. The badge work does not touch the node finder.

Independent check by the sase-1b1 land agent at master 372ecc97c3: a targeted `just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_agents_node_finder.py::test_node_finder_i_hidden_png_snapshot` passed once (visual run 216afafd6219480a88d3595daad3a64f). So the instability is intermittent: the fail rate is unknown and was seen only in multi-sample verify under full-run load. Next step: capture several samples, diff them to find the unsettled region, and make the test wait on that condition.

## Notes

[2026-10-30T08:43:23Z · sase-1ou.6.land--3] Dormant-flake closeout under the approved sase-1ou dormant_flakes=close decision, 2026-10-30. Not reproducing in the reviewed 30-day evidence window (since 2026-09-30): 802 gate-eligible full-lane records (30 days, at most five failures) plus all 4328 primary ToolRun failure-signature groups; current and historical node aliases/sibling scope searched. Recent scheduled Full CI 40976564464/41011050293, Master Gate 41023260975, and Full CI 40400940314 reviewed. Both scheduled visual manifests and complete capture logs were inspected; no matching failure, and applicable named snapshot records are byte-equal unchanged. Visual nodes are not assumed covered by the ordinary full-run store. Read the full bead, notes and +1 observation dates; no observation in that window and no active epic owns this task. Evidence index file:explicit:890dff19d49df1c066f5a3eb. This is canceled tracking, not a claim of a verified production fix. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-1bh: node_finder_i_hidden PNG golden captures nondeterministically (4 distinct hashes across verify samples) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.6.land--3][1] | Audit all evidence and aliases before applying the approved dormant-flakes close decision | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
