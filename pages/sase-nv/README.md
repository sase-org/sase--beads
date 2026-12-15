# Bead: sase-nv — flake-baseline gate keeps failing on historical records for nodes that have since been fixed

[Bead Pages](../README.md) / sase-nv

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ns.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-ns.land.md) · **Size:** large
**Created:** 2026-08-16 19:20:03 EDT · **Closed:** 2026-08-16 21:46:07 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j5][1] | the same gate's already-fixed sibling case (renamed/deleted node IDs reported as stale via the collectible-node oracle). Its close left the 'node still collects but has been fixed' case unhandled, which is exactly this bead. |
| related | [bead:sase-mp][2] | one of the four non-config node IDs in the current 13; still-live evidence that a file-wide effective-after bump would erase along with the fixed config nodes. |
| related | [bead:sase-mv][3] | the config-cache flake whose fix (commit 3a22ff04f, epic sase-ns) turned nine of the thirteen gated node IDs into historical-only evidence. Its filing note (SCOPE WIDENING, sase-mj.land) records why an effective-after bump was declined a... |
| related | [bead:sase-o0][4] | closed task that built the '# fixed-at:' mechanism this task applies. Its remediation (add the directive) is done; this task is the separate work of declaring the already-landed fixes that predate the syntax. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j5/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-mp/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-mv/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o0/README.md

<!-- sase:links:end -->

## Description

`just check-full`'s last gate, `just selection-health --fail-on-new-flake`, currently fails on athena with 13 reproducible-flake node IDs above tests/reproducible_flake_baseline.txt (window: records after the file's `# effective-after: 2026-08-15T17:22:27Z` marker).

Seven of the thirteen are the config / config-cache nodes that epic sase-ns just fixed in commit 3a22ff04f (`fix(config): isolate config cache from test-owned CONFIG_DIR`):

  tests/test_config.py::test_legacy_overlay_is_discovered_but_not_a_complete_owner
  tests/test_config.py::test_machine_overlays_require_matching_selector_and_keep_ordinary_overlays
  tests/test_config.py::test_selected_overlay_identity_cannot_be_overridden_by_other_sources
  tests/test_config_cache.py::test_clear_config_cache_forces_reload
  tests/test_config_cache.py::test_clear_config_cache_resets_config_token_time_gate
  tests/test_config_cache.py::test_current_config_token_refresh_is_single_flight
  tests/test_config_cache.py::test_explicit_invalidation_wins_race_with_background_refresh
  tests/test_config_cache.py::test_first_config_token_read_does_not_start_worker
  tests/test_config_cache.py::test_yaml_content_cache_survives_config_cache_clear

The remaining ones belong to other beads (tests/ace/tui/test_top_bar_order.py::test_override_pills_keep_narrow_top_bar_in_bounds -> sase-mp, tests/main/test_var_integration.py::test_var_cli_end_to_end..., tests/test_bead/test_cli_golden.py::test_bead_cli_golden_contract[stats], tests/test_query_profile.py::test_provider_query_schema_derives_fields_from_the_notes_fixture).

The defect: `_flake_evidence_nodeids` (tests/_test_selection_health_correlation.py) flags a node once it fails across two disjoint change sets with an *interleaved* independent pass. Interleaving is evaluated between the two recorded failures, so once that shape exists in the durable store it is permanent: a later green full lane, however many, can never clear it. Every full-run record backing these nine config nodes was written by workspaces running trees that predate 3a22ff04f (newest: ~/.sase/test-selection/gh_sase-org__sase/20260816T230240Z-e50d8a9537a1-1091606-full-run.json, recorded 2026-08-16T23:08:29Z at commit e50d8a953). The fix works -- the evidence simply cannot be retired.

Today the only lever is to hand-bump `# effective-after:` in tests/reproducible_flake_baseline.txt, which is all-or-nothing: bumping it far enough to drop the fixed config nodes also erases the still-live evidence for sase-mp and the var/bead-stats/query-profile nodes, which is exactly what the sase-mj land agent declined to do when it filed sase-mv (see that bead's SCOPE WIDENING note).

Impact: `just check-full` cannot go green on this host for any agent, on any tree, until someone resolves this by hand -- so the gate that exists to catch new flakes is currently a permanent red that every landing agent has to explain away.

Adjacent, already-solved precedent: sase-j5 taught the gate to report renamed/deleted node IDs as *stale* rather than as live flakes (`stale_flake_nodeids`, collectible-node oracle). This bead is the sibling case the same design left open: the node still collects and now passes, but its historical failure evidence is immortal.

Fix directions to weigh: record a per-node 'fixed at <commit>' retirement in the baseline file so evidence older than that commit is ignored for that node only; or treat a run of N consecutive eligible passes after the last recorded failure as retiring that node's evidence; or make `effective-after` expressible per node instead of only file-wide.

Discovered by epic sase-ns's land agent, routed from a PROPOSED FOLLOW-UP note left on phase bead sase-ns.2 (which explicitly deferred the aging-out decision to the land agent / sase-mv closer).

## Notes

[2026-08-16T23:20:24Z · sase-ns.land] RELATED: sase-j5 — the same gate's already-fixed sibling case (renamed/deleted node IDs reported as stale via the collectible-node oracle). Its close left the 'node still collects but has been fixed' case unhandled, which is exactly this bead.

[2026-08-16T23:20:39Z · sase-ns.land] RELATED: sase-mv — the config-cache flake whose fix (commit 3a22ff04f, epic sase-ns) turned nine of the thirteen gated node IDs into historical-only evidence. Its filing note (SCOPE WIDENING, sase-mj.land) records why an effective-after bump was declined as a way to clear this class.

[2026-08-16T23:20:54Z · sase-ns.land] RELATED: sase-mp — one of the four non-config node IDs in the current 13; still-live evidence that a file-wide effective-after bump would erase along with the fixed config nodes.

[2026-08-17T01:45:41Z · sase-ns.6.1] Implemented direction 3's mechanism (per-node '# fixed-at: <UTC timestamp> <nodeid>' baseline directive) carrying direction 1's framing (a human declares a node fixed and names the commit). Rejected direction 2 (N consecutive eligible passes retires evidence) because the still-live sase-mp node (test_top_bar_order.py::test_override_pills_keep_narrow_top_bar_in_bounds) has ~90 eligible passes since its last failure and is dormant, not fixed -- any N that retires the nine config nodes would retire it too, which the bead's exit criteria call a bug. Rejected direction 1 literally (git-ancestor-based retirement) because git_ancestor_oracle cannot distinguish 'not an ancestor' from 'never fetched', which would make retirement depend on each workspace's fetch state; a timestamp compared against recorded_at is deterministic and reuses the same mechanism as the existing file-wide effective-after lever. Implementation: RetiredEvidenceOracle threaded through _flake_evidence_nodeids/reproducible_flake_nodeids/stale_flake_nodeids (tests/_test_selection_health_correlation.py), BASELINE_FIXED_AT_PREFIX parsing + _retired_evidence_oracle + _retirement_lines diagnostics in tools/selection_health, and nine # fixed-at: entries for the 3a22ff04f config-cache fix in tests/reproducible_flake_baseline.txt.

[2026-08-17T01:46:07Z · sase-ns.6.1] Verified: python3 tools/selection_health --fail-on-new-flake retires all nine config/config-cache nodes (24 pre-fix failure records discounted, none of the nine appear as flakes) while the four live nodes (sase-mp, var-integration, bead-cli-golden[stats], query-profile) are still reported -- confirmed explicitly by re-running with a copy of the baseline that keeps the nine # fixed-at: lines but drops every node-id entry, which reported exactly those four plus test_config_center_state (sibling phase sase-ns.6.2's untouched entry) plus 3 flakes unrelated to this phase that accumulated in the shared multi-tenant store since the plan was drafted (recorded as PROPOSED FOLLOW-UP notes on sase-ns.6.1). 25/25 new+extended tests pass (tests/test_test_selection_health_flake_retirement.py, tests/test_selection_health_tool.py), ruff+mypy clean on all changed files, just test-scoped (783 tests) passes.

[2026-08-25T22:01:42Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j5

[2026-08-25T22:01:43Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-mv

[2026-08-25T22:01:45Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-mp

## Lineage

```mermaid
flowchart TD
    n0["sase-nv: flake-baseline gate keeps failing on historical records for nodes that have since been fixed [closed]"]
```
