# Bead: sase-wv — test\_single\_section\_cycles\_to\_top\_in\_both\_directions fails under just check-full's full parallel lane, passes in isolation

[Bead Pages](../README.md) / sase-wv

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-wm.land` · **Size:** large
**Created:** 2026-09-05 01:59:22 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | retired umbrella for ACE TUI fails-parallel/passes-isolated flakes; its close note mandates this narrow node-specific record and re-measurement with just test-contention |
| related | [bead:sase-j7][2] | in-progress epic fixing the sase-ct flake class at its root (process-global state leaking between tests); this prompt-panel node may be another instance of that class |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md

<!-- sase:links:end -->

## Description

Discovered by epic sase-wm's verify phase (bead sase-wm.5, PROPOSED FOLLOW-UP note #2, 2026-09-05) while verifying the Projects-tab init flow: the epic's just check-full run completed but failed this prompt-panel section-navigation node, and the same node passed immediately when rerun alone on the unchanged tree (master fab5ccc37). The failure is unrelated to the init-flow changes under test. Per retired umbrella sase-ct's close policy, this is a narrow node-specific record; re-measure with just test-contention and check tests/reproducible_flake_baseline.txt before treating it as reproducible.

---

\## Flake report

- **Test:** `tests/ace/tui/widgets/test_prompt_panel_section_navigation_targets.py::test_single_section_cycles_to_top_in_both_directions`
- **Repro:** `just check-full`

Failed once under just check-full's full parallel test lane during sase-wm.5 verification (tree at master fab5ccc37, 2026-09-05); an immediate isolated rerun of the single node on the same unchanged tree passed. One observation, so the fail rate is unmeasured; not yet reproduced serially. RELATED: sase-ct (retired umbrella for fails-parallel/passes-isolated ACE TUI nodes).

## Lineage

```mermaid
flowchart TD
    n0["sase-wv: test_single_section_cycles_to_top_in_both_directions fails under just check-full's full parallel lane, passes in isolation [closed]"]
```
