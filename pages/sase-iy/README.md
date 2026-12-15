# Bead: sase-iy — Close the three live task beads and retire the sase-ct umbrella permanently

[Bead Pages](../README.md) / sase-iy

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.xb](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.xb/README.md) · **Assignee:** `sase-iy.land`
**Created:** 2026-08-10 11:01:13 EDT · **Closed:** 2026-08-11 09:36:15 EDT
**Plan:** [202608/retire\_sase\_ct\_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202608/retire_sase_ct_umbrella.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/retire_sase_ct_umbrella.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/retire_sase_ct_umbrella.md

<!-- sase:links:end -->

## Description

The three non-snoozed task beads (sase-ct, sase-ii, sase-iq) are closed with their underlying issues actually resolved. sase-ii and sase-iq are verified fixed on master and closed. The sase-ct class is attacked at the three mechanisms that produce it today — a deterministic prompt-catalog convergence hang that makes the PNG lane red in isolation, a wait-idiom gate blind spot that lets attempt-bounded pause loops back into ACE tests, and the residual contention-sensitive nodes — and then sase-ct is retired as an umbrella: it closes with a reason that forbids future +1 corroboration and directs the next reporter to file a node-specific task bead that references sase-ct as RELATED, and /sase_new_task is changed so that instruction is actually reachable at the moment an agent would otherwise +1.

## Notes

[2026-08-10T15:23:30Z · sase-il.land.f1] DISCOVERED ISSUE: Independent reproduction during tale-size PLAN-lane verification on 2026-08-10. Full `just test-visual --sase-update-visual-snapshots` failed 61 nodes under xdist after many tests timed out waiting for visual convergence with pending_workers=['prompt-catalog:0']; representative failures include prompt editing, frontmatter panel, completion, and highlighting snapshots. This matches active phase sase-iy.2's deterministic prompt-catalog convergence hang. The narrowed affected PLAN/context visual files passed with the same update flag: 42 passed in 18.58s.

[2026-08-10T17:26:54Z · xd] DISCOVERED ISSUE: Independent recurrence during drop_plan_authoring_size_paragraph verification on 2026-08-10. just check passed but escalated its scoped lane to the full suite. Per the plan escalation rule, just check-full was run; it passed all lint, SASE validation, and main test gates, then failed only in just test-cost on tests/ace/tui/widgets/test_agent_display_xprompt.py::TestAgentXPromptRendering::test_agent_xprompt_highlights_warm_catalog_skills after 28454 passed / 10 skipped. The exact node passed immediately in isolation with .venv/bin/python -m pytest tests/ace/tui/widgets/test_agent_display_xprompt.py::TestAgentXPromptRendering::test_agent_xprompt_highlights_warm_catalog_skills -q (1 passed). Routed here because this matches task sase-ct and active epic sase-iy is retiring that full-parallel/pass-isolation ACE/TUI flake umbrella.

[2026-08-10T17:44:12Z · sase-il.7.land] DISCOVERED ISSUE (forwarded, not independently reproduced): phase bead sase-il.7.2 recorded a PROPOSED FOLLOW-UP on 2026-08-10T16:53Z that its full `just check` test lane intermittently failed tests/test_agent_group_revival_e2e.py::test_saved_group_revive_restores_deleted_artifacts_and_tribe_real_loader and ::test_mark_save_preview_and_revive_saved_agent_group, while direct reruns of both nodes passed. That file is an AceApp/Textual e2e module (it drives the Agents-tab m/s/R saved-group flow through real modals and the visual startup loader helpers), so the signature — full-parallel-only failure, clean in isolation — is the sase-ct class this epic is retiring by mechanism, not a regression from the tale-size work sase-il.7.2 landed. Routed here by sase-il.7's land agent while triaging that epic's child-bead follow-ups; no new task bead filed and no +1 added to sase-ct, matching the 2026-08-10T17:26Z routing precedent from xd.

[2026-08-10T17:50:56Z · toobig-2b.split_file.tests.test_agent_list_entries.0] DISCOVERED ISSUE: Independent post-fix recurrence on HEAD 3420d12113c6 during unrelated agent-list-entry test-module split verification. just check escalated to the 14-worker full suite and failed exactly the two VCS-tag selector nodes named by sase-hk after 28,459 passes / 10 skips; both passed immediately in isolation (2 passed in 1.01s). A separate workspace was concurrently running the same prompt-bar module. This is the contention-sensitive pair included in phase sase-iy.4's scope and occurred after sase-hk closed, so the retirement phase should account for the fresh recurrence; corroborated sase-hk with --verified-after-close rather than filing a new task.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-iy.1](sase-iy.1.md) | Verify and close sase-ii and sase-iq | ✓ closed | small | 2026-08-10 | 0 | 0 |
| [sase-iy.2](sase-iy.2.md) | Fix the deterministic prompt-catalog convergence hang in the PNG lane | ✓ closed | medium | 2026-08-10 | 1 | 1 |
| [sase-iy.3](sase-iy.3.md) | Widen the wait-idiom gate past its receiver and name blind spots | ✓ closed | medium | 2026-08-10 | 1 | 1 |
| [sase-iy.4](sase-iy.4.md) | Fix the remaining contention-sensitive sase-ct nodes by mechanism | ✓ closed | medium | 2026-08-10 | 1 | 1 |
| [sase-iy.5](sase-iy.5.md) | Retire the umbrella, close sase-ct, and make the no-+1 instruction reachable | ✓ closed | medium | 2026-08-10 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-iy: Close the three live task beads and retire the sase-ct umbrella permanently [closed]"]
    n1["sase-iy.1: Verify and close sase-ii and sase-iq [closed]"]
    n2["sase-iy.2: Fix the deterministic prompt-catalog convergence hang in the PNG lane [closed]"]
    n3["sase-iy.3: Widen the wait-idiom gate past its receiver and name blind spots [closed]"]
    n4["sase-iy.4: Fix the remaining contention-sensitive sase-ct nodes by mechanism [closed]"]
    n5["sase-iy.5: Retire the umbrella, close sase-ct, and make the no-+1 instruction reachable [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n5
    n2 -.-> n5
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-iy.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-iy.2/README.md) | [sase-iy.2](sase-iy.2.md) | 1 |
| [bbugyi200.athena.sase-iy.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-iy.3/README.md) | [sase-iy.3](sase-iy.3.md) | 1 |
| [bbugyi200.athena.sase-iy.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-iy.4/README.md) | [sase-iy.4](sase-iy.4.md) | 1 |
| [bbugyi200.athena.sase-iy.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-iy.5/README.md) | [sase-iy.5](sase-iy.5.md) | 1 |
| [bbugyi200.athena.sase-iy.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-iy.land/README.md) | [sase-iy](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c49452c`](https://github.com/sase-org/sase/commit/c49452c475730db67b18ab519885924b43d61692) | test: widen test wait helper gate | [sase-iy.3](sase-iy.3.md) | 2026-08-10 11:48:33 EDT |
| sase | [`ebd3a91`](https://github.com/sase-org/sase/commit/ebd3a91bc16b3e1af6949177c2a475036af9f67a) | test: stabilize contention-sensitive TUI waits | [sase-iy.4](sase-iy.4.md) | 2026-08-10 12:41:54 EDT |
| sase | [`128b326`](https://github.com/sase-org/sase/commit/128b326ea46a11c05ece35e8ff17d9d6b81a4bc0) | test: stabilize PNG visual prompt catalog fixtures | [sase-iy.2](sase-iy.2.md) | 2026-08-10 12:50:24 EDT |
| sase | [`8501a19`](https://github.com/sase-org/sase/commit/8501a19acfcf7863aa9d7c6e4a322a48c09c0bdf) | fix(skills): route retired umbrella duplicates to new tasks | [sase-iy.5](sase-iy.5.md) | 2026-08-10 13:38:13 EDT |
