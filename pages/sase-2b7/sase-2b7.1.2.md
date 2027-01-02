# Bead: sase-2b7.1.2 — Tree rules in sase-core, and \`sase project tree\`

[Bead Pages](../README.md) / [sase-2b7.1](sase-2b7.1.md) / sase-2b7.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2b7.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2b7.plan.md) · **Assignee:** `sase-2b7.1.2` · **Size:** medium
**Created:** 2027-01-01 17:17:20 EST · **Closed:** 2027-01-02 03:52:54 EST
**Plan:** [202701/area\_project\_tree.md](https://github.com/sase-org/sase--plans/blob/main/202701/area_project_tree.md)

## Description

tree: build the tree, its order and its problems in sase-core, then show it with `sase project tree` and a parent line in `sase project show`.

## Notes

[2027-01-02T08:52:40Z · sase-2b7.1.2] PROPOSED FOLLOW-UP: +1 evidence for existing flake sase-1vw — test_limit_two_with_four_runs_never_overlaps_more_than_two failed once in a loaded scoped check (2 failed, 76458 passed), then passed 3 of 3 times alone and in the next full check.

[2027-01-02T08:52:47Z · sase-2b7.1.2] API for the next phases: sase.project_tree.load_project_tree(records, check_visibility=...) returns the core tree. Its nodes are ordered parents first, and each has id (the directory key, or the identity of a stand-in), parent, lineage, children, in_loop, repo.address and repo.visibility. It reads the working checkout, not committed files, so the children phase needs its own committed-file reader.

[2027-01-02T08:52:54Z · sase-2b7.1.2] Added sase_core::project_tree (order, lineage, stand-ins, loops, area under a project, shared addresses, no-parent remark) with its binding, and sase project tree [PROJECT] [-j], plus Type, Parent and Lineage in sase project show. Docs and the sase_project skill source are updated; the skill still needs deploying after landing. Verified on the latest master of both repos: sase-core check passes and the full sase check passes. Tests cover loops, a missing parent, an area under a project, duplicate addresses, stable order, gh_old-owner__dev matching by origin, and git: and Enterprise parents. On athena, sase project tree lists all 14 projects as having no parent, as expected until the plant phase.

## Dependencies

- **Depends on:** [sase-2b7.1.1](sase-2b7.1.1.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [sase-2b7.1.3](sase-2b7.1.3.md) ◐ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-2b7.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2b7.1.2/README.md) | [sase-2b7.1.2](sase-2b7.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@95937f5`](https://github.com/sase-org/sase-core/commit/95937f521bdab1ad92a85ded996652b9913bacd5) | feat(project-tree): build the project tree and its problems | [sase-2b7.1.2](sase-2b7.1.2.md) | 2027-01-02 03:54:02 EST |
