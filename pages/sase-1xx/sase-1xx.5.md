# Bead: sase-1xx.5 — History, recents, cycling, and prefix writers understand clusters

[Bead Pages](../README.md) / [sase-1xx](README.md) / sase-1xx.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6l.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6l.plan.md) · **Assignee:** `sase-1xx.5` · **Size:** medium
**Created:** 2026-12-13 19:18:37 EST · **Closed:** 2026-12-14 00:03:20 EST
**Plan:** [202612/multi\_project\_tags.md](https://github.com/sase-org/sase--plans/blob/main/202612/multi_project_tags.md)

## Description

surfaces: move the sase-core pin and teach prompt history, project recents, Ctrl+P cycling, tag readers, and every prefix writer to treat side-by-side tags as one unit, before the syntax can launch.

## Notes

[2026-12-14T05:03:00Z · sase-1xx.5] CONTRACT for later phases. sase.project_tags now has find_project_tag_clusters(text, catalog=None), leading_project_tag_cluster, and primary_project_tag_text (reading only: each cluster reduced to its first tag). ProjectTagCluster.members[].tag is the display name and .refs the launchable refs. The effective_*vcs_workflow_tag* helpers, extract_vcs_ref, resolve_ref_from_prompt, extract_known_project_vcs_launch_ref, completion root, mobile and follow-up readers all take the first tag, so a cluster that slips through unrewritten RESOLVES to its first project: phase launch must fail closed in guard_project_tags_for_launch_units, because ref resolution will not. replace_vcs_workflow_tags lives in sase.macro._parsing_vcs_targets; UI-thread callers pass load_tag_catalog=False. validate_project_tags_with_catalog still rejects every cluster (one-target rule). tools/validate_sase_core_rs lists project_tag_clusters only; phase launch adds project_tag_rewrite_clusters and project_tag_errors when it calls them. The pin was already moved past the cluster commit by sase-1xx.3.

[2026-12-14T05:03:08Z · sase-1xx.5] PROPOSED FOLLOW-UP: readers ignore an explicit project group — for `%{#gh:a | #gh:b} do x`, effective_find_vcs_workflow_tag returns the second branch with a stray brace (`#gh:b} `) and effective_vcs_workflow_tag returns None, so recents, the launch toast, history rows, and the project: filter miss or misname prompts typed as `%{+a | +b}`, although clusters are handled. Same on the base tree.

[2026-12-14T05:03:13Z · sase-1xx.5] PROPOSED FOLLOW-UP: corroborates existing flake sase-1v2 — test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads leaked one FinalizerInventoryWorkerResult in check run 68fb21211d85457197d2049fe1a24cf6 and in 1 of 3 isolated reruns; the final check run 5d6eed72c1bb04d3ccc2a149fe4493a6 passed.

[2026-12-14T05:03:20Z · sase-1xx.5] Prompt history, recents, Ctrl+P/Ctrl+N cycling, tag readers, and every prefix writer now treat side-by-side tags as one unit. Verified: sase tool run check passed on the final tree (run 5d6eed72c1bb04d3ccc2a149fe4493a6); 16 prompt-history, overlay, and tag-highlight PNG snapshots unchanged; new tests cover each surface. Replayed 12,906 local history prompts through old and new code: the reader helpers changed for exactly one prompt, a real +sase +bob-cli cluster, and all 71 changed -P replays were ones where the old code put the prefix in front of an existing target. Also fixed on the way: history rows showed directory keys instead of project names, inherited refs and Ctrl+P were inserted inside %m:%{a | b}, and old side-by-side # refs would have been displayed as tags. Clusters still cannot launch.

## Dependencies

- **Depends on:** [sase-1xx.2](sase-1xx.2.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [sase-1xx.7](sase-1xx.7.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xx.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.5/README.md) | [sase-1xx.5](sase-1xx.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`84fe328`](https://github.com/sase-org/sase/commit/84fe3284073571a66ffa5148b86a890897e57ed3) | feat(project-tags): treat side-by-side tags as one unit outside launch | [sase-1xx.5](sase-1xx.5.md) | 2026-12-14 00:04:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xx.5][1] | Confirm the close landed | 2 |
| read-by | [agent:sase-1xx.6][2] | Prior phase notes inform counts work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.6/README.md

<!-- sase:referenced-by:end -->
