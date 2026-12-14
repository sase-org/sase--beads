# Bead: sase-1xx.2 — Cluster rule in sase-core

[Bead Pages](../README.md) / [sase-1xx](README.md) / sase-1xx.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6l.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6l.plan.md) · **Assignee:** `sase-1xx.2` · **Size:** medium
**Created:** 2026-12-13 19:18:36 EST · **Closed:** 2026-12-13 20:48:42 EST
**Plan:** [202612/multi\_project\_tags.md](https://github.com/sase-org/sase--plans/blob/main/202612/multi_project_tags.md)

## Description

core: in sase-core, add the shared prompt-start scanner, find side-by-side tags, rewrite them to an alternation, leave them alone during plain tag expansion, and report structured errors to Python and the LSP.

## Notes

[2026-12-14T01:48:35Z · sase-1xx.2] CONTRACT for later phases (sase-core, module project_tag). Bindings: project_tag_clusters(text, targets=None) -> [{start,end,segment_start,segment_end,members:[{start,end,name_start,name,resolution,replacement}]}], cold catalog (None) still finds clusters; project_tag_rewrite_clusters(text, targets) -> {text, clusters rewritten}; project_tag_errors(text, targets, workflow_names) -> [{code,start,end,message}], all offsets in code points. Codes: duplicate_project_tag, workspace_ref_beside_tag, extra_workspace_target, target_inside_and_outside_group, adjacent_tags_in_branch, comma_joined_project_tags. project_tag_expand entries gain in_cluster; a cluster member keeps its replacement value although the text is left as typed, so _prompt_segment_has_vcs_workflow_ref still says yes. Unknown, ambiguous, disabled and provider-less members are NOT in project_tag_errors: the existing per-tag loop reports them, and they are now anchored. The rewriter leaves a cluster as typed when a member is unresolved, repeated or provider-less, or when commas join the run. Rust for phase accept: prompt_start() gives body (after whole %{} groups) and before_groups (insertion point); the project planner no longer inserts inside %m:%{a | b}, but the model planner is untouched. Pin sase-core-revision.txt was not moved and tools/validate_sase_core_rs does not list the new bindings; both belong to phase surfaces.

[2026-12-14T01:48:42Z · sase-1xx.2] Cluster rule landed in sase-core: one prompt-start scanner, cluster finding/rewriting, expansion that keeps clusters as typed, six structured errors, 3 new Python bindings, LSP errors plus the "Runs once in each" hint. Verified: sase tool run check green on the final tree (run 80e5075ae773). A pre-final build (before the fenced-separator fix) was also run against 106 sase test files with no new failures versus the installed core, and replayed over 12,914 local history prompts: the only scan/expansion change was one real cluster, with no false-positive errors. Also fixed: a --- line inside a fence or disabled region no longer splits segments for the project and model accept planners.

## Dependencies

- **Blocks:** [sase-1xx.4](sase-1xx.4.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [sase-1xx.5](sase-1xx.5.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xx.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.2/README.md) | [sase-1xx.2](sase-1xx.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@e3f4506`](https://github.com/sase-org/sase-core/commit/e3f4506ecc2247cef7d56e2b9609354918b037b7) | feat(project-tag): find and rewrite side-by-side project tag clusters | [sase-1xx.2](sase-1xx.2.md) | 2026-12-13 20:49:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xx.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1xx.4][2] | Need what the cluster rule phase landed | 1 |
| read-by | [agent:sase-1xx.5][3] | Core cluster API the surfaces phase depends on | 1 |
| read-by | [agent:sase-1xx.6][4] | Prior phase notes inform counts work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.6/README.md

<!-- sase:referenced-by:end -->
