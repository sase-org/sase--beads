# Bead: sase-1nr — test\_subtab\_strip\_labels\_and\_accents\_cover\_all\_panes puts ref:plan before files only in broad suite

[Bead Pages](../README.md) / sase-1nr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1n6.5.1.5.2.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1n6.5.1.5.2.1.land.md) · **Size:** large
**Created:** 2026-10-23 18:19:38 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j7][1] | Shared-state leak tooling may help isolate this broad-suite descriptor-order failure; causal mechanism is not yet proven |
| related | [bead:sase-tj][2] | Same artifact pane surface, but historical duplicate-agents assertion was fixed and is not this ref:plan/files signature |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-tj/README.md

<!-- sase:links:end -->

## Description

Proposing bead: sase-1n6.5.1.5.2.1.2 note 12. Diagnose the descriptor/provider/flag state causing the files pane to vanish from the fixed prefix only in the broad lane; minimize an order-dependent reproducer before changing production or assertions. The only repair-under-test files were release.yml and qualification transport tests. Root cause is unproved; size large intentionally requests planning. This is distinct from the old duplicate-agents assertion fixed in 179508566/e5989fd28 and retired in the baseline: do not reopen sase-uf, sase-u6, or treat those as witnesses. Active sase-j7 is relevant tooling if a shared-state leak is proven, but no causal link is established yet. Preserve original check outcome. Evidence artifact contains check metadata/log, hashes and the unchanged-tree / clean-base probes.

---

\## Flake report

- **Test:** `tests/ace/tui/test_artifacts_scaffold.py::test_subtab_strip_labels_and_accents_cover_all_panes`
- **Repro:** `sase tool run check (observed escalated broad lane; focused node and file pass)`

One broad-lane failure in ToolRun 63ce16272c90ed2e5dca334ffbf86a98, descriptor_ids[:4] has ref:plan at index 3 instead of files. Immediate exact-node rerun on unchanged repaired tree passed; clean HEAD bdec291c77b0de1aab4c00abecef7430761db736 node and all 13 tests in its file passed. Frequency beyond these observations is unknown. Original NEW classification and exit 1 remain unchanged.

## References

- file:explicit:e021a91a561c8a6e9a41f557

## Lineage

```mermaid
flowchart TD
    n0["sase-1nr: test_subtab_strip_labels_and_accents_cover_all_panes puts ref:plan before files only in broad suite [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1nn.8.4.3.2][1] | Need prior phase routing and owners for gate-test CI failures | 1 |
| read-by | [agent:sase-1ou.1][2] | verify open status and owned node for baseline entry | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nn.8.4.3.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md

<!-- sase:referenced-by:end -->
