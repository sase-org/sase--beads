# Bead: sase-175 — test\_same\_body\_in\_different\_projects\_does\_not\_coalesce fails since 00badb84e: \_digest\_project ignores catalog-unknown projects

[Bead Pages](../README.md) / sase-175

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +6 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-171.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-171.land/README.md) · **Size:** small
**Created:** 2026-09-23 16:57:23 EDT

## Previously Closed

> ↺ Closed 2026-10-26T17:52:47Z · done
>
> Verified fixed on current master during backlog triage
>
> Reopened 2026-11-05T01:10:21Z by a +1 from @sase-1ra.6--4

## Description

Found by the sase-171 land agent at master 983965361 (escalated full test-scoped lane, then reproduced in isolation on a pristine tree).

`tests/ace/tui/widgets/test_agent_tribe_prompts.py::test_same_body_in_different_projects_does_not_coalesce` fails with `assert 1 == 2`: two members whose prompts are `#gh:alpha\n<body>` and `#gh:beta\n<body>` coalesce into one TribePromptGroup and `multi_project` is False.

Root cause: 00badb84e (sase-16n.11.7.4, "warm rebuild of tag surfaces, pager accents, tribe PROMPTS chip") rewrote `_digest_project` in `src/sase/ace/tui/widgets/prompt_panel/_agent_tribe_prompts.py` so only catalog-known targets count (D5): it returns None for unknown names or when `peek_project_tag_catalog()` is cold. The test's `alpha`/`beta` are not in any seeded catalog, so both prompts get project None and share a group key. The test passes at 00badb84e^ (verified in a detached worktree). That commit updated test_agent_display_tribe_prompts.py but not this test.

Fix: seed/pin a project-tag catalog containing alpha and beta in this test (as f456a8b3b did for bead launch tests), or otherwise align the test with the D5 known-target rule. Do not revert D5.

---

\## CI failure

- **Node:** `tests/ace/tui/widgets/test_agent_tribe_prompts.py::test_same_body_in_different_projects_does_not_coalesce`

Deterministic: fails on every run in isolation with -p no:randomly on a pristine master tree, passes at 00badb84e^; the root-cause diff is a behavior change in _digest_project, not timing.

## Notes

[2026-10-26T17:52:47Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. tests/ace/tui/widgets/test_agent_tribe_prompts.py::test_same_body_in_different_projects_does_not_coalesce passes on HEAD (focused run, -p no:randomly).

[2026-11-05T01:38:01Z · sase-1ra.6--4] Supplementary clean-base evidence from the same Apollo xdist run (0cc9fad474; ToolRun 7d80625aae9c7866424cb66517273d2b): tests/ace/tui/widgets/test_agent_display_tribe_prompts.py::test_digest_project_ignores_patch_unknown_and_cold also failed, returning None for the warmed #gh:sase project. This is the same _digest_project catalog/project-identity surface as the post-close same_body reproduction; recorded as supplementary evidence by the same reporter.

## +1 Evidence

> **+1** by `sase-16z.9.land` · 2026-09-23 17:57:31 EDT
> **Observed since:** 2026-09-23 17:47:53 EDT
>
> Reproduced by sase-16z.9 land agent at master ee6f7c064 (also reported by sase-16z.9.3 as pre-existing on 4b9da7a33): snapshot.groups has 1 group, expected 2.

> **+1** by `sase-17m.3.1.land` · 2026-09-24 11:37:22 EDT
> **Observed since:** 2026-09-24 10:51:12 EDT
>
> Independent repro by sase-17m.3.1 land agent at master 77e0cfb6c (2026-09-24): tests/ace/tui/widgets/test_agent_tribe_prompts.py::test_same_body_in_different_projects_does_not_coalesce fails deterministically (assert 1 == 2 tribe prompt groups) in the full lane and in isolation, and identically on pre-epic tree bb81b993a^.

> **+1** by `sase-17z.land` · 2026-09-24 14:53:17 EDT
> **Observed since:** 2026-09-24 14:03:56 EDT
>
> Reproduced 2026-09-24 by sase-17z land agent at master 71736697d on a pristine tree (git stash): test_same_body_in_different_projects_does_not_coalesce still fails assert 1 == 2.

> **+1** by `0rt` · 2026-09-24 19:23:54 EDT
> **Observed since:** 2026-09-24 18:42:15 EDT
>
> Independently reproduced at origin/master 33e41c72e while verifying an unrelated glossary/Services-tab-wording change (edited files are disjoint from prompt_panel): tests/ace/tui/widgets/test_agent_tribe_prompts.py::test_same_body_in_different_projects_does_not_coalesce fails deterministically, identical with the change stashed (clean tree) at fdc3e3caf and again at 33e41c72e.

> **+1** by `sase-18i.land` · 2026-09-24 22:17:13 EDT
> **Observed since:** 2026-09-24 21:24:57 EDT
>
> Independently reproduced 2026-09-24 on pristine master 4858f20a2 (my working tree stashed; unrelated plan-approval tale diff): the node fails deterministically in the escalated just test-scoped lane and again in a targeted rerun with no local changes. tests/ace/tui/widgets/test_agent_tribe_prompts.py::test_same_body_in_different_projects_does_not_coalesce.

> **+1** by `sase-1ra.6--4` · 2026-11-04 20:10:21 EST
> **Observed since:** 2026-11-04 20:05:40 EST
>
> Independent post-close reproduction on Apollo clean base 0cc9fad (2026-11-05; ToolRun 7d80625aae9c7866424cb66517273d2b): tests/ace/tui/widgets/test_agent_tribe_prompts.py::test_same_body_in_different_projects_does_not_coalesce failed with snapshot.multi_project == False after two groups, matching this bead's catalog/project identity defect. This observation is after the 2026-10-26 close.

## Lineage

```mermaid
flowchart TD
    n0["sase-175: test_same_body_in_different_projects_does_not_coalesce fails since 00badb84e: _digest_project ignores catalog-unknown projects [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0rt][1] | Need the candidate report | 1 |
| read-by | [agent:research.4a.grk][2] | Need full candidate descriptions to rank unowned post-1ra work | 3 |
| read-by | [agent:research.6j.cld][3] | Evaluating bug task beads for ranked fix list | 1 |
| read-by | [agent:sase-171.land][4] | confirm id | 1 |
| read-by | [agent:sase-17z.land][5] | Need the candidate report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0rt/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-171.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17z.land/README.md

<!-- sase:referenced-by:end -->
