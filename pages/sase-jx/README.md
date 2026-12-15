# Bead: sase-jx — Mark chops that outrun their lumberjack's interval in the AXE tab

[Bead Pages](../README.md) / sase-jx

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.ye](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.ye/README.md) · **Assignee:** `sase-jx.land`
**Created:** 2026-08-12 09:05:51 EDT
**Plan:** [202608/axe\_chop\_overrun\_indicator.md](https://github.com/sase-org/sase--plans/blob/main/202608/axe_chop_overrun_indicator.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/axe_chop_overrun_indicator.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-1hd][2] | Epic marking jobs that outrun their routine interval; the waits routine overruns (24.4s vs 10s) largely because of this scan |
| related | [bead:sase-q1][3] | that in-progress epic already tracks a third stale ACE PNG golden from the same visual run (tests/ace/tui/visual/test_ace_png_snapshots_axe.py::test_axe_chop_overrun_narrow_png_snapshot, 38412/809216 changed pixels), recorded on the epic... |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/axe_chop_overrun_indicator.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hd/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-q1/README.md

<!-- sase:links:end -->

## Description

The AXE tab visibly marks every chop whose run time reaches or exceeds its lumberjack's interval — on the sidebar row, in the lumberjack overview table, and in the chop detail header — so the operator can tell at a glance which chop is stretching its lumberjack's cycle and needs a longer interval or a lumberjack of its own.

## Notes

[2026-08-17T00:33:53Z · sase-ns.land--1] DISCOVERED ISSUE: the AXE chop-overrun narrow PNG golden is stale on master f8b4ebb11, credibly caused by this epic's phase sase-jx.4 ('Render the overrun mark across the AXE tab'). REPRODUCTION (workspace sase_14, clean master, after a from-scratch 'just install'): '.venv/bin/pytest -q -n 0 -m visual tests/ace/tui/visual/' -> 16 failed, 681 passed, 14 deselected in 1506s; one of the sixteen is tests/ace/tui/visual/test_ace_png_snapshots_axe.py::test_axe_chop_overrun_narrow_png_snapshot. Magnitude (.pytest_cache/sase-visual summary.txt): 38412/809216 changed pixels (4.75%), 38383 material (4.74%), expected and actual both 872x928 — a content-scale change, not sub-pixel renderer noise. CAUSAL LINK: the node's fixture is named for this epic's feature (chop overrun in the narrow AXE layout) and sase-jx.4 is the phase that added the overrun mark to the sidebar row, lumberjack overview table, and chop detail header; no PNG golden was regenerated. IMPACT is contained: the visual suite is excluded from 'just test' and 'just test-cost', so 'just check' and 'just check-full' stay green and no landing agent is blocked — consistent with the owner's 2026-08-14 decision to deprioritize PNG drift (see closed sase-l8/sase-dl). Recorded here rather than as a task because this epic is active and owns the change; its land agent should confirm the diff shows only the intended overrun mark and then regenerate this golden with --sase-update-visual-snapshots. Reported by the task-bead triage agent, 2026-08-16.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-jx.1](sase-jx.1.md) | Overrun classifier in the Rust core | ✓ closed | medium | 2026-08-12 | 1 | 1 |
| [sase-jx.2](sase-jx.2.md) | Record how long a chop actually blocked its tick | ✓ closed | small | 2026-08-12 | 1 | 1 |
| [sase-jx.3](sase-jx.3.md) | Classify each chop while collecting AXE snapshots | ✓ closed | medium | 2026-08-12 | 1 | 1 |
| [sase-jx.4](sase-jx.4.md) | Render the overrun mark across the AXE tab | ✓ closed | medium | 2026-08-12 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-jx: Mark chops that outrun their lumberjack's interval in the AXE tab [in_progress]"]
    n1["sase-jx.1: Overrun classifier in the Rust core [closed]"]
    n2["sase-jx.2: Record how long a chop actually blocked its tick [closed]"]
    n3["sase-jx.3: Classify each chop while collecting AXE snapshots [closed]"]
    n4["sase-jx.4: Render the overrun mark across the AXE tab [closed]"]
    n5["sase-jx.5: Finish and land the AXE chop-overrun indicator [closed]"]
    n6["sase-jx.5.1: Repair the classifier's timestamp and per-run contract [closed]"]
    n7["sase-jx.5.2: Integrate per-run and responsive rendering in AXE [closed]"]
    n8["sase-jx.5.3: Ratchet the published core dependency contract [closed]"]
    n9["sase-jx.5.4: Verify and close epic sase-jx [closed]"]
    n10["sase-jx.5.5: Finish the sase-jx.5 landing audit and closeout [closed]"]
    n11["sase-jx.5.5.1: Align the chop-detail API documentation with selected-run rendering [closed]"]
    n12["sase-jx.5.5.2: Complete verification, integration, follow-up disposition, and closeout [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n5 --> n6
    n5 --> n7
    n5 --> n8
    n5 --> n9
    n5 --> n10
    n10 --> n11
    n10 --> n12
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n4
    n6 -.-> n7
    n6 -.-> n8
    n7 -.-> n8
    n8 -.-> n9
    n11 -.-> n12
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-jx.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-jx.1/README.md) | [sase-jx.1](sase-jx.1.md) | 1 |
| [bbugyi200.athena.sase-jx.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-jx.2/README.md) | [sase-jx.2](sase-jx.2.md) | 1 |
| [bbugyi200.athena.sase-jx.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-jx.3/README.md) | [sase-jx.3](sase-jx.3.md) | 1 |
| [bbugyi200.athena.sase-jx.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-jx.4/README.md) | [sase-jx.4](sase-jx.4.md) | 1 |
| [bbugyi200.athena.sase-jx.5.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-jx.5.1/README.md) | [sase-jx.5.1](sase-jx.5.1.md) | 1 |
| [bbugyi200.athena.sase-jx.5.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-jx.5.2/README.md) | [sase-jx.5.2](sase-jx.5.2.md) | 1 |
| [bbugyi200.athena.sase-jx.5.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-jx.5.3/README.md) | [sase-jx.5.3](sase-jx.5.3.md) | 1 |
| [bbugyi200.athena.sase-jx.5.5.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-jx.5.5.1/README.md) | [sase-jx.5.5.1](sase-jx.5.5.1.md) | 1 |
| [bbugyi200.athena.sase-jx.5.5.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-jx.5.5.2/README.md) | [sase-jx.5.5.2](sase-jx.5.5.2.md) | 1 |
| [bbugyi200.athena.sase-jx.5.5.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-jx.5.5.land.md) | [sase-jx.5.5](sase-jx.5.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`46773f6`](https://github.com/sase-org/sase/commit/46773f606446985acdc9ca2ca0112fbca2802d78) | feat(axe): preserve script wall-clock through chop run finalization | [sase-jx.2](sase-jx.2.md) | 2026-08-12 10:10:57 EDT |
| sase-core | [`sase-core@c1a0a73`](https://github.com/sase-org/sase-core/commit/c1a0a7361d2caf81c7255d568ed8684b1b230c2a) | feat(axe\_overrun): add chop-overrun classifier with PyO3 bindings | [sase-jx.1](sase-jx.1.md) | 2026-08-12 10:11:12 EDT |
| sase | [`2f1512c`](https://github.com/sase-org/sase/commit/2f1512c7cf527cf475ff0a618c0d96598d008238) | feat(axe): classify chop overruns in snapshots | [sase-jx.3](sase-jx.3.md) | 2026-08-12 10:38:08 EDT |
| sase | [`d4c4efd`](https://github.com/sase-org/sase/commit/d4c4efda57da358787c94801d3d8cdea038c05af) | feat(axe): render overrun indicator across AXE tab surfaces | [sase-jx.4](sase-jx.4.md) | 2026-08-12 11:49:14 EDT |
| sase-core | [`sase-core@46ce1fe`](https://github.com/sase-org/sase-core/commit/46ce1fe9f1696f869007107114502b1b27f24bf6) | fix(axe\_overrun): validate started\_at unconditionally and align per-run ratios | [sase-jx.5.1](sase-jx.5.1.md) | 2026-08-12 12:29:09 EDT |
| sase | [`888453d`](https://github.com/sase-org/sase/commit/888453d3981c68e54c261e6153d1858e78a984cd) | fix: correct AXE overrun dashboard rendering | [sase-jx.5.2](sase-jx.5.2.md) | 2026-08-12 12:56:09 EDT |
| sase | [`688eec2`](https://github.com/sase-org/sase/commit/688eec2bda77374340aef20e0fe948a128401102) | build(deps): ratchet core binding floor | [sase-jx.5.3](sase-jx.5.3.md) | 2026-08-12 13:31:13 EDT |
| sase | [`c184102`](https://github.com/sase-org/sase/commit/c18410204785d62e7017ebba119f9c59f1ef301b) | docs(ace): fix update\_chop\_display docstring for selected-run overrun | [sase-jx.5.5.1](sase-jx.5.5.1.md) | 2026-08-12 14:19:04 EDT |
| sase | [`b4c6038`](https://github.com/sase-org/sase/commit/b4c6038e64bfd83e39e071d05ba055057c1426c1) | build(deps): ratchet sase-core-rs floor | [sase-jx.5.5.2](sase-jx.5.5.2.md) | 2026-08-12 14:59:45 EDT |
| sase | [`2ba70f0`](https://github.com/sase-org/sase/commit/2ba70f07f2c33352a8454da1188b5365ba5c0dcd) | test(axe): rebaseline compact layout goldens | [sase-jx.5.5](sase-jx.5.5.md) | 2026-08-12 15:35:25 EDT |
| sase--plans | [`sase--plans@2904d5e`](https://github.com/sase-org/sase--plans/commit/2904d5eb2b9ec8a896fe922f695d84e7c550533e) | chore(plans): mark AXE landing plans done | [sase-jx.5.5](sase-jx.5.5.md) | 2026-08-12 15:42:07 EDT |
