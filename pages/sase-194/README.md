# Bead: sase-194 — Admin Center agent-CLI/plugins PNG snapshots capture the component list at a nondeterministic scroll offset

[Bead Pages](../README.md) / sase-194

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17x.13.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-17x.13.land.md) · **Size:** small
**Created:** 2026-09-25 08:34:50 EDT · **Closed:** 2026-10-30 04:43:11 EDT

## Description

Three Admin Center (Updates/Plugins pane) PNG snapshots capture the left component list at a
nondeterministic scroll offset, so they drift by exactly one list row between runs on an
unchanged tree. Found by the sase-17x.13 land agent at master ea130c678 (2026-09-25); not
caused by the Command Line epic (no Command Line code renders in these tests).

Nodes:
- tests/ace/tui/visual/test_ace_png_snapshots_config_center_agent_cli_install.py::test_config_center_updates_mark_all_clis_png_snapshot
- tests/ace/tui/visual/test_ace_png_snapshots_config_center_agent_cli_install.py::test_config_center_agent_cli_install_detail_png_snapshot
- tests/ace/tui/visual/test_ace_png_snapshots_config_center_plugins.py::test_config_center_plugins_community_detail_png_snapshot

Observations (same tree, ea130c678, no local diff):
1. Full `just test-visual` (all ACE + pager visual tests, 3 unrelated deterministic failures
   deselected; host load ~9): all three reported `updated`. The candidate list starts one row
   lower than the golden: the golden's first row is `sase-core v1.4.2` and its last visible
   row is `Antigravity CLI`; the capture's first row is `Plugins · Built-in` and its last
   visible row is `Muse Code latest v1.3.0-R3401.1 [script]`. Everything else, including the
   detail panel, is identical.
2. Targeted rerun `just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_config_center_agent_cli_install.py tests/ace/tui/visual/test_ace_png_snapshots_config_center_plugins.py`
   (27 tests): only `config_center_updates_mark_all_clis_120x40` drifted; the other two
   matched their goldens.

So the list's scroll-to-highlight settle is timing dependent. The tests highlight a row
(`_highlight_row(pane, "cli:qwen")`) and force a detail render, but they do not wait for the
list's scroll offset to settle before `assert_page_png`. The likely fix is a wait on the list's
`scroll_offset` / highlighted-row visibility, or pinning the scroll explicitly, followed by a
deliberate regeneration if the settled offset differs from the goldens.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_config_center_agent_cli_install.py::test_config_center_updates_mark_all_clis_png_snapshot`
- **Repro:** `just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_config_center_agent_cli_install.py tests/ace/tui/visual/test_ace_png_snapshots_config_center_plugins.py`

3 of 3 nodes drifted by one list row in a full just test-visual run at ea130c678; 1 of 3 drifted in an immediate targeted rerun on the same tree (27 passed, updated=1). Parallel xdist runs only; serial repro not attempted.

## Notes

[2026-09-26T01:08:14Z · sase-17x.13.10.land] Supplement from the sase-17x.13.10 land agent: a third full just test-visual on the same evening (run ac3da3d511a2424f9b63693d0155ea71) also drifted config_center_plugins_uninstall_preview_120x40 in the same Admin Center component-list region, while update_preview and plugins_install_preview did not drift that time. So the affected set varies run to run, which points to nondeterminism rather than stale content.

[2026-10-30T08:43:11Z · sase-1ou.6.land--3] Dormant-flake closeout under the approved sase-1ou dormant_flakes=close decision, 2026-10-30. Not reproducing in the reviewed 30-day evidence window (since 2026-09-30): 802 gate-eligible full-lane records (30 days, at most five failures) plus all 4328 primary ToolRun failure-signature groups; current and historical node aliases/sibling scope searched. Recent scheduled Full CI 40976564464/41011050293, Master Gate 41023260975, and Full CI 40400940314 reviewed. Both scheduled visual manifests and complete capture logs were inspected; no matching failure, and applicable named snapshot records are byte-equal unchanged. Visual nodes are not assumed covered by the ordinary full-run store. Read the full bead, notes and +1 observation dates; no observation in that window and no active epic owns this task. Evidence index file:explicit:890dff19d49df1c066f5a3eb. This is canceled tracking, not a claim of a verified production fix. +1 to reopen.

## +1 Evidence

> **+1** by `sase-17x.13.10.land` · 2026-09-25 20:52:01 EDT
> **Observed since:** 2026-09-25 19:05:11 EDT
>
> Independent reproduction by the sase-17x.13.10 land agent on master 7cb835953: a full just test-visual (run 9449fcad3a9144099623213debd5bf8c, sase_41 workspace) drifted config_center_updates_mark_all_clis_120x40 (list scrolled one row: sase-core row visible at top) plus four more Admin Center agent-CLI list goldens in the same region: config_center_agent_clis_history_120x40, config_center_agent_clis_history_all_120x40, config_center_agent_clis_update_preview_120x40, config_center_plugins_install_preview_120x40. In those four the Claude Code row's trailing up-arrow wraps onto its own line in the capture but not in the golden, which fits the same overflow/scroll-offset nondeterminism (the list's usable width changes with its scroll state). Unverified: whether those four share the root cause or are a separate width change.

## Lineage

```mermaid
flowchart TD
    n0["sase-194: Admin Center agent-CLI/plugins PNG snapshots capture the component list at a nondeterministic scroll offset [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-17x.13.10.land][1] | Candidate owner for config_center PNG drift found in sase-17x.13.10 full visual run | 1 |
| read-by | [agent:sase-1ou.6.land--3][2] | Audit all evidence and aliases before applying the approved dormant-flakes close decision | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17x.13.10.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
