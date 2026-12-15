# Bead: sase-xa — test\_get\_content\_height\_reserve\_uses\_last\_title\_not\_trailing\_roster\_row fails under just check's parallel test-scoped lane, passes in isolation

[Bead Pages](../README.md) / sase-xa

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-4o.conflict\_resolver.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-4o.conflict_resolver.0/README.md) · **Size:** medium
**Created:** 2026-09-05 20:39:19 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | retired umbrella for ACE TUI fails-parallel/passes-isolated flakes; its close note mandates this narrow node-specific record and re-measurement with just test-contention |
| related | [bead:sase-j7][2] | in-progress epic fixing the sase-ct flake class at its root (process-global state leaking between tests); this prompt-panel node may be another instance of that class |
| related | [bead:sase-x6][3] | same test file and same active_section_identity/rerender navigation-test suite; sase-x6 tracks three deterministic failures in this file while this node instead reproduces only under the parallel lane |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-x6/README.md

<!-- sase:links:end -->

## Description

Discovered while landing an unrelated split of src/sase/bead/conflict_resolver.py into multiple files (no TUI code touched, tree at master 15c6b7a00). just check's parallel test-scoped lane failed this node alongside three other nodes in the same file already tracked as sase-x6 (deterministic active_section_identity==None failures); unlike those three, an isolated pytest rerun of this specific node on the same unchanged tree passed cleanly, matching the fails-parallel/passes-isolated shape of the retired sase-ct umbrella rather than sase-x6's deterministic shape. RELATED: sase-ct (retired umbrella for ACE TUI fails-parallel/passes-isolated nodes) and sase-j7 (in-progress epic fixing that flake class at its root).

---

\## Flake report

- **Test:** `tests/ace/tui/widgets/test_prompt_panel_section_navigation_targets.py::test_get_content_height_reserve_uses_last_title_not_trailing_roster_row`
- **Repro:** `just check`

Failed once under just check's parallel test-scoped lane (2026-09-05, master 15c6b7a00); an immediate isolated pytest rerun of the single node on the same unchanged tree passed. One fail / one pass observed, fail rate unmeasured, not yet reproduced serially with just test-contention.

## +1 Evidence

> **+1** by `sase-x8.land` · 2026-09-05 22:32:17 EDT
> **Observed since:** 2026-09-05 22:22:47 EDT
>
> Phase sase-x8.1 PROPOSED FOLLOW-UP note #1 independently observed 3-4 failures in tests/ace/tui/widgets/test_prompt_panel_section_navigation_targets.py during unrelated full just check runs, with varying subsets and isolated passes. The fourth-node shape matches this task's test_get_content_height_reserve_uses_last_title_not_trailing_roster_row flake; the phase's artifact-context diff did not touch prompt-panel code.

## Lineage

```mermaid
flowchart TD
    n0["sase-xa: test_get_content_height_reserve_uses_last_title_not_trailing_roster_row fails under just check's parallel test-scoped lane, passes in isolation [closed]"]
```
