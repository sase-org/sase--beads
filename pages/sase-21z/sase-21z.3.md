# Bead: sase-21z.3 — Give every piece of pending refresh work a runner

[Bead Pages](../README.md) / [sase-21z](README.md) / sase-21z.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7g.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7g.plan.md) · **Assignee:** `sase-21z.3` · **Size:** medium
**Created:** 2026-12-21 08:52:07 EST · **Closed:** 2026-12-21 11:50:03 EST
**Plan:** [202612/agents\_tab\_auto\_refresh.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md)

## Description

scheduler-ownership: run the auto broad load through guarded completion and drain on every exit path, keep delta dirs that arrive during a load, and acknowledge dirty flags and tokens only after a covering apply succeeds.

## Notes

[2026-12-21T16:48:27Z · sase-21z.3] PROPOSED FOLLOW-UP: Add a managed-tmp horizon for git-mirror-fetch-pool — check 249ce39ef6a134ae181c9624a105f84f failed tests/test_managed_tmp_reaper.py::test_every_literal_managed_tmpdir_bucket_has_a_horizon on this new bucket; related same-node prior flake sase-12i was canceled and does not cover this new root cause.

[2026-12-21T16:49:37Z · sase-21z.3] PROPOSED FOLLOW-UP: Review new mirror directory-operation sites in the artifact audit — check 249ce39ef6a134ae181c9624a105f84f failed tests/test_agent_artifact_directory_operation_audit.py with _git_mirror_git.py:create_bare_mirror and :serve_clone; related sase-1p5 covered different workspace-snapshot sites and does not cover these causes.

[2026-12-21T16:50:03Z · sase-21z.3] Implemented guarded ownership and drain for broad Agents refreshes; exact artifact delta batches now retain concurrent work and acknowledge dirty state only after a covering apply. Focused suite passed: 144 tests. Full check 249ce39ef6a134ae181c9624a105f84f exposed two out-of-scope audit failures in unmodified files (git-mirror-fetch-pool horizon and two mirror directory-operation sites); both were recorded as PROPOSED FOLLOW-UP notes.

## Dependencies

- **Depends on:** [sase-21z.1](sase-21z.1.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [sase-21z.5](sase-21z.5.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21z.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.3/README.md) | [sase-21z.3](sase-21z.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`da64d5d`](https://github.com/sase-org/sase/commit/da64d5dc43377b67a99a0c25a8f28fb1f35879e4) | fix(ace): preserve pending agents refresh work | [sase-21z.3](sase-21z.3.md) | 2026-12-21 11:51:47 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21z.3][1] | Need the complete phase note and history state before implementation | 4 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.3/README.md

<!-- sase:referenced-by:end -->
