# Bead: sase-205.3 — Finish safe research publication migration and replay

[Bead Pages](../README.md) / [sase-205](README.md) / sase-205.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-205.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-205.land.md) · **Assignee:** `sase-205.3.land`
**Created:** 2026-12-18 13:38:19 EST · **Closed:** 2026-12-18 18:32:12 EST
**Plan:** [202612/finish\_research\_publication\_recovery.md](https://github.com/sase-org/sase--plans/blob/main/202612/finish_research_publication_recovery.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/finish_research_publication_recovery.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/finish_research_publication_recovery.md

<!-- sase:links:end -->

## Description

Research publication preserves historical records across migration and replay, rolls back interrupted changes, and only settles the selected linked requests after a successful publication.

## Notes

[2026-12-18T23:07:56Z · sase-205.3.land] FOLLOW-UP TRIAGE (sase-205.3.2 note #1, ToolRun bd793ece915fdc327915525262ed0b39): (1) test_plan_validate.py::test_failure_json_envelope_has_core_parity was already recorded on active legend epic sase-208 and fixed by sase-208.3 (938e144088); verified passing on master 9e752ed1b6 (1 passed in 3.60s) — declined new task or duplicate note. (2) test_axe_run_agent_runner_deferred_workspace_outcomes.py::test_repeat_stop_exits_before_workspace_claim_and_run_loop matched open flake task sase-1f1 and passed in isolation on 9e752ed1b6 (1 passed in 4.33s) — corroborated sase-1f1 with +1; no new task created.

[2026-12-18T23:08:37Z · sase-205.3.land] LANDING REVIEW at 9e752ed1b6: All 3 phases closed done (e81cb45c27, 7be3405f29, b1080e1bd6), 0 NO COMMIT entries, 0 epic-symbol entries on sase-205.3 or parent sase-205, 179 focused agents_sync tests pass, just docs-lint passes (3 unrelated contribute/ warnings), and 7 non-epic post-start commits add no agents_sync conflicts. Reproduced 4 remaining History-phase (sase-205.3.2) gaps against plan:202612/finish_research_publication_recovery.md: (1) cross-owner global_name relationship targets lose target.owner in _relationships_for / InventoryRelationship / _retain_unresolved_fallback and fail Rust validate_snapshot; (2) build_relationships shares a flat covered_targets set across runs/kinds (dropping wait when parent resolves same target), nests timestamp_misses inside for run in current:, and retains missing required source_run_id targets (crashing validate_snapshot); (3) _research_layout_divergences and read_merge_base_runs silently skip failed reads of ls-tree-listed blobs; (4) _replay_export_pass never rechecks research layout divergences on each integration pass (including rejected-push retry) and skips sibling research scanning for dotted selections. Proposing small closeout tale to fix these 4 gaps, add regression tests, and close sase-205.3 and parent sase-205.

[2026-12-18T23:32:12Z · sase-205.3.land--code] Fixed the 4 History-phase defects (target_owner preservation in InventoryRelationship/_relationships_for/_merge_relationship_rows/_retain_unresolved_fallback, scoped covered_targets + hoisted timestamp_misses loop + _target_is_retained guard in build_relationships, fail-closed ls-tree blob reads in _research_layout_divergences and read_merge_base_runs, and per-pass research layout recheck + dotted research shard scan in _replay_export_pass), added 7 regression tests (37 passed in focused suite), and ran sase tool run check (aa7b70c65639d6c31124c3ecb32f9068: no_new_failures — test (scoped), ruff, docs contract, SASE validation passed; only 14 pre-existing KNOWN mypy/sase-209 symvision items).

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-205.3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-205.3.land.md) | [sase-205.3](sase-205.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c485956`](https://github.com/sase-org/sase/commit/c48595640e3353ac2cae101f2aaf8bf54c97ddd0) | fix(agents-sync): fix research replay relationship retention and layout guards | [sase-205.3](sase-205.3.md) | 2026-12-18 18:36:48 EST |
| sase--plans | [`sase--plans@4d4e804`](https://github.com/sase-org/sase--plans/commit/4d4e8047fdd7db37ebab333038400a18b8b0a7c8) | docs(plans): mark sase-205.3 and sase-205 plans done | [sase-205.3](sase-205.3.md) | 2026-12-18 18:38:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-205.3.1][1] | Need the epic decisions and phase notes governing this work | 2 |
| read-by | [agent:sase-205.3.3][2] | Verify parent epic criteria for closing child phase sase-205.3.3 | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.3.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-205.3.3/README.md

<!-- sase:referenced-by:end -->
