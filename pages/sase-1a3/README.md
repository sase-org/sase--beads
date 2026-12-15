# Bead: sase-1a3 — agents\_auto\_approve\_workflow\_child\_alignment PNG golden drifts: deck spread footer shows 'main 1' instead of 'main 0' in some full visual runs

[Bead Pages](../README.md) / sase-1a3

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17x.13.10.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17x.13.10.land/README.md) · **Size:** large
**Created:** 2026-09-25 21:07:50 EDT · **Closed:** 2026-10-26 13:58:24 EDT

## Description

Found by the sase-17x.13.10 land agent. In 1 of 3 full just test-visual runs on master 7cb835953 plus a Command Line-only diff (run .pytest_cache/sase-visual/runs/ac3da3d511a2424f9b63693d0155ea71 in the sase_41 workspace; 1040 passed), agents_auto_approve_workflow_child_alignment_120x40 drifted. The only changed pixels are the deck spread footer count: the golden reads 'spread main 0 · files 0 · tools 0', the capture 'spread main 1 · files 0 · tools 0'. The two earlier full runs the same evening (9449fcad…, 12dae007…) did not drift. The main-card count likely depends on whether an async main-card load lands before capture. Root cause not investigated; no Command Line code renders in this test.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_auto_approve.py::test_agents_auto_approve_workflow_child_alignment_png_snapshot`
- **Repro:** `just test-visual (full run under host load ~15-20)`

1 drift in 3 full runs on an unchanged tree; diff bbox (1181,900)-(1192,916) is only the 'main N' digit.

## Notes

[2026-10-26T17:58:24Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. cf550a0e57 (2026-10-13, sase-1kl.2) makes _deliver_main_document re-sync deck availability when async Main-card deliveries land after the display pass; its code comment cites sase-1a3 ('subtitle can stick at main 0'), adds regression tests in tests/ace/tui/widgets/test_agent_detail_deck_source.py and regenerates the auto_approve golden; no sighting since.

## Lineage

```mermaid
flowchart TD
    n0["sase-1a3: agents_auto_approve_workflow_child_alignment PNG golden drifts: deck spread footer shows 'main 1' instead of 'main 0' in some full visual runs [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1kl.2][1] | visual-lane phase: main 0/1 footer race may be this flake | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1kl.2/README.md

<!-- sase:referenced-by:end -->
