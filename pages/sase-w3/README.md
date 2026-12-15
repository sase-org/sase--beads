# Bead: sase-w3 — Artifact link-follow reliability

[Bead Pages](../README.md) / sase-w3

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.b` · **Assignee:** `sase-w3.land`
**Created:** 2026-09-03 12:48:25 EDT
**Plan:** [202609/link\_follow\_reliability.md](https://github.com/sase-org/sase--plans/blob/main/202609/link_follow_reliability.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/link_follow_reliability.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/link_follow_reliability.md

<!-- sase:links:end -->

## Description

Following a link from the Artifacts Links panel ($0) or the link rail ($1-$9) virtually never fails: refs resolve to real row identities, filtered-out rows are revealed by narrow ^-reversible query rewrites, loading is never reported as absence, and only genuinely dangling refs still warn.

## Notes

[2026-09-04T17:06:45Z · r] DISCOVERED ISSUE: During unrelated family-runtime monitor-starter verification on 2026-09-04 at HEAD ae196a367bf2f0a48533ce3af48e735c73ee44ff, just check is blocked at lint (toobig): src/sase/ace/tui/actions/link_follow.py has 1066 lines against the 1000-line limit. The local runtime diff does not touch that source file; git status only shows src/sase/ace/tui/models/agent_time.py, tests/ace/tui/widgets/test_agent_list_runtime_compute.py, and tests/ace/tui/test_link_follow.py wait-lint pragmas. This is a deterministic static lint failure, not a flake, and it is causally tied to this epic's link-follow action work.

[2026-09-06T04:09:07Z · sase-x7.2.1.land] DISCOVERED ISSUE: this epic's tests poison the process-global _link_follow_outcomes counter, failing the SASE global leak detector at the end of a full check-full run. Reported by phase agent sase-x7.2.1.3 (epic sase-x7.2.1, migration kit) on 2026-09-05 23:04 EDT: monitored 'just check-full' eg9wdjhm5xty completed pytest with 38779 passed / 14 skipped and then failed ONLY the global leak detector, on 26 poisoning entries from tests/ace/tui/test_link_follow.py, test_link_follow_hydration.py, test_link_follow_ladder.py, and test_link_trail.py mutating sase.ace.tui.actions.link_follow._link_follow_outcomes. Direct rerun of those four modules passed (52 passed in 1.18s), so it only surfaces in a whole-suite run. Root cause confirmed by inspection at master 16153bf56: _link_follow_outcomes is a module-level collections.Counter defined in src/sase/ace/tui/actions/_link_follow_types.py:19 that production code increments on every follow-link outcome, and tests/ace/tui/test_link_follow_ladder.py:81 calls _link_follow_outcomes.clear() and then asserts counts on it (line 87) with no save/restore fixture. Both the counter and that test were added by this epic's phase sase-w3.5 (df465e063, 'feat(ace): add identity query fields and identity-reveal rung'); 457041681 later moved the counter into _link_follow_types.py. The detector that catches it is the instrument built by phase sase-j7.2 of epic sase-j7 (process-global state leaking between tests), so the fix belongs here at the source, not there. Suggested remedy: an autouse fixture that snapshots and restores _link_follow_outcomes around each test in those modules, or making the counter injectable so tests never touch the module global.

[2026-10-19T21:49:43Z · 127.w0--code] DISCOVERED ISSUE: The approved CI repair plan plan:202610/fix_master_gate_and_full_ci_reds.md reproduced a pending-query link-follow race. On the unfixed tree, a 0.5 s delay in ArtifactQuerySession.evaluate_artifact_query_many made both tests/ace/tui/test_link_follow_bounded_panes.py::test_archived_plan_reveals_through_path_context_after_scan and tests/ace/tui/test_link_follow_entry_points.py::test_matrix_archived_plan_via_links_panel follow a still-rendered archived row after kind:active committed, leaving the query at kind:active instead of reaching the path: context rung. Both pass when the test waits until the query result removes the target. request_entry_target()/select_entry_target() may trust stale _rows while the query is pending; the plan suggests checking related ArtifactQuerySession panes too. This is a product race within the link-follow reliability scope; deferred to epic follow-up as instructed by the plan.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-w3.1](sase-w3.1.md) | Canonical ref→row resolution rules in sase-core | ✓ closed | large | 2026-09-03 | 1 | 2 |
| [sase-w3.2](sase-w3.2.md) | Panes resolve refs; the follow path addresses by canonical ref | ✓ closed | medium | 2026-09-03 | 0 | 1 |
| [sase-w3.3](sase-w3.3.md) | Tri-state completion and the follow coordinator | ✓ closed | large | 2026-09-03 | 1 | 1 |
| [sase-w3.4](sase-w3.4.md) | The generic host-owned reveal ladder | ✓ closed | large | 2026-09-03 | 1 | 1 |
| [sase-w3.5](sase-w3.5.md) | Identity query fields and the identity-reveal rung | ✓ closed | medium | 2026-09-03 | 1 | 2 |
| [sase-w3.6](sase-w3.6.md) | Reveal visibility and Links-panel pre-flagging | ✓ closed | small | 2026-09-03 | 1 | 1 |
| [sase-w3.7](sase-w3.7.md) | Targeted hydration for never-fetched rows | ✓ closed | large | 2026-09-03 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-w3: Artifact link-follow reliability [in_progress]"]
    n1["sase-w3.1: Canonical ref→row resolution rules in sase-core [closed]"]
    n2["sase-w3.2: Panes resolve refs; the follow path addresses by canonical ref [closed]"]
    n3["sase-w3.3: Tri-state completion and the follow coordinator [closed]"]
    n4["sase-w3.4: The generic host-owned reveal ladder [closed]"]
    n5["sase-w3.5: Identity query fields and the identity-reveal rung [closed]"]
    n6["sase-w3.6: Reveal visibility and Links-panel pre-flagging [closed]"]
    n7["sase-w3.7: Targeted hydration for never-fetched rows [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n4 -.-> n6
    n4 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-w3.1](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.apollo.sase-w3.1.md) | [sase-w3.1](sase-w3.1.md) | 1 |
| [bbugyi200.apollo.sase-w3.3](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.apollo.sase-w3.3.md) | [sase-w3.3](sase-w3.3.md) | 1 |
| [bbugyi200.apollo.sase-w3.4](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.apollo.sase-w3.4.md) | [sase-w3.4](sase-w3.4.md) | 1 |
| [bbugyi200.apollo.sase-w3.5](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.apollo.sase-w3.5.md) | [sase-w3.5](sase-w3.5.md) | 2 |
| [bbugyi200.apollo.sase-w3.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-w3.6/README.md) | [sase-w3.6](sase-w3.6.md) | 1 |
| [bbugyi200.apollo.sase-w3.7](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.apollo.sase-w3.7.md) | [sase-w3.7](sase-w3.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8c3e7b6`](https://github.com/sase-org/sase/commit/8c3e7b6bffd9f518ec33ce1698f717b69a49a394) | feat: use core artifact row resolution | [sase-w3.1](sase-w3.1.md) | 2026-09-03 17:06:53 EDT |
| sase-core | [`sase-core@30fe0b2`](https://github.com/sase-org/sase-core/commit/30fe0b283820af47514ff1ba2202919888373049) | feat: nonical ref to row resolution rules in sase-core (sase-w3.1) | [sase-w3.1](sase-w3.1.md) | 2026-09-03 17:20:02 EDT |
| sase | [`b93a189`](https://github.com/sase-org/sase/commit/b93a1894ddc88153bc85446a029092097cc393b3) | feat: Panes resolve refs; the follow path addresses by canonical ref (sase-w3.2) | [sase-w3.2](sase-w3.2.md) | 2026-09-04 06:47:49 EDT |
| sase | [`82dc1e2`](https://github.com/sase-org/sase/commit/82dc1e2246875a66a8084b79d62baed734a2728a) | feat(ace): tri-state link-follow coordinator for artifact panes (sase-w3.3) | [sase-w3.3](sase-w3.3.md) | 2026-09-04 08:05:59 EDT |
| sase | [`0f66320`](https://github.com/sase-org/sase/commit/0f66320dffd890e83975d016e0d18c8b2e4d5b39) | feat(tui): add host-owned artifact link reveal ladder | [sase-w3.4](sase-w3.4.md) | 2026-09-04 10:59:05 EDT |
| sase | [`a81bc8d`](https://github.com/sase-org/sase/commit/a81bc8d5982c01c951294da4a1d3d0c22d844176) | feat(ace): show link-reveal lens chip and pre-flag Links-panel rows (sase-w3.6) | [sase-w3.6](sase-w3.6.md) | 2026-09-04 11:41:36 EDT |
| sase | [`ae196a3`](https://github.com/sase-org/sase/commit/ae196a367bf2f0a48533ce3af48e735c73ee44ff) | feat(ace): add targeted hydration for artifact link-follow panes | [sase-w3.7](sase-w3.7.md) | 2026-09-04 12:09:16 EDT |
| sase | [`df465e0`](https://github.com/sase-org/sase/commit/df465e063ad94af3e01aa9db964d931fbc1891f6) | feat(ace): add identity query fields and identity-reveal rung (sase-w3.5) | [sase-w3.5](sase-w3.5.md) | 2026-09-04 19:31:03 EDT |
| sase-core | [`sase-core@3e99850`](https://github.com/sase-org/sase-core/commit/3e99850e17d6ee555dc35974b6b7f7ff6325b1ad) | feat(query): prefix-match sha field values in the evaluator | [sase-w3.5](sase-w3.5.md) | 2026-09-04 21:42:50 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:127.w0--code][1] | Check whether the in-progress link-follow epic owns the pending-query selection race | 1 |
| read-by | [agent:research.8p.cld][2] | Audit open artifact-link defects for blog disclaimer evidence | 1 |
| read-by | [agent:sase-1gt.land][3] | Check whether the artifact-read validation failure was caused by the active link-follow epic | 1 |
| read-by | [agent:sase-1vb.4][4] | check link-follow reliability ownership for sase-1vb.4 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.127.w0.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.8p.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1gt.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vb.4/README.md

<!-- sase:referenced-by:end -->
