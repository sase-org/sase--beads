# Bead: sase-260.1.2 — The projects config key, tag catalog, and project CLI

[Bead Pages](../README.md) / [sase-260.1](sase-260.1.md) / sase-260.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-260--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-260.md) · **Assignee:** `sase-260.1.2` · **Size:** medium
**Created:** 2026-12-27 15:46:12 EST · **Closed:** 2026-12-28 05:50:14 EST
**Plan:** [202612/configured\_projects.md](https://github.com/sase-org/sase--plans/blob/main/202612/configured_projects.md)

## Description

config: add the projects key, feed it into the tag catalog, and make sase project add, list, show, and doctor understand configured names.

## Notes

[2026-12-28T09:29:26Z · sase-260.1.2] PROPOSED FOLLOW-UP: Isolate GitHub creation metadata in existing onboarding tests — test_create_gate_option_allows_apply took 50 s in a focused run and wizard tests spawned gh repo license list and gh api orgs/... while exercising fixture data. Stub describe_repo_creation and probes where tests do not exercise live providers.

[2026-12-28T09:50:53Z · sase-260.1.2] PROPOSED FOLLOW-UP: Ensure sase-bob is available before checking external Symvision pragmas — tool run 263c645f98a94f7177ad82c53ef585b4 stopped at six errors in host_completion.py, bead_binding.py and approved_launch.py. An archive of clean base 9498bdf2da reproduced the identical six errors with no linked sase-bob checkout. Opening the current linked repo made all six go away.

[2026-12-28T10:49:58Z · sase-260.1.2] PROPOSED FOLLOW-UP: Review queued_model_alias in the artifact marker path audit — test_tracked_marker_path_passing_sites_are_reviewed reports src/sase/ace/tui/widgets/prompt_panel/_agent_model_pacing.py:queued_model_alias as an extra item in tool run 0df8681880e5492d61c50ced6469dd01 and an isolated rerun. The same test failed identically on a clean archive of 9498bdf2da. No matching open task was found.

[2026-12-28T10:50:14Z · sase-260.1.2] Implemented user-only projects, shared Rust matching for tags and onboarding, doctor, list/show/add and the New Project wizard. Existing sase-core pin already contains 1803e80. Verified host isolation, manual setup guard, preserved local aliases, durable wizard apply and unchanged list JSON. 519 focused tests and 10 unchanged snapshots passed. just check 0df8681880e5492d61c50ced6469dd01 passed every lint and docs stage and 72,443 tests. Removed a stale overlay mock after that run, with 39 related tests passing on rerun. The other failure, the queued_model_alias path audit, reproduced identically on clean 9498bdf2da and is noted for follow-up. No epic symbols remain.

## Dependencies

- **Depends on:** [sase-260.1.1](sase-260.1.1.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-260.1.3](sase-260.1.3.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-260.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.2/README.md) | [sase-260.1.2](sase-260.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`296a8cf`](https://github.com/sase-org/sase/commit/296a8cf101139f0e4d5817acff557d613394b219) | feat(project): support configured projects across machines | [sase-260.1.2](sase-260.1.2.md) | 2026-12-28 07:30:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.8.1.3][1] | Find any task cited for the five configured-project failures that reproduce on the clean base | 2 |
| read-by | [agent:sase-260.1.2][2] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-260.1.5][3] | See what earlier phases landed and noted | 1 |
| read-by | [agent:sase-260.1.6][4] | Check earlier phase notes for the API I build on | 1 |
| read-by | [agent:sase-26s.1.land][5] | Landing sase-26s.1: is the red TUI import budget already recorded | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.6/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md

<!-- sase:referenced-by:end -->
