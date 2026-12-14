# Bead: sase-1xx.6 — Show the true agent count before launch

[Bead Pages](../README.md) / [sase-1xx](README.md) / sase-1xx.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6l.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6l.plan.md) · **Assignee:** `sase-1xx.6` · **Size:** medium
**Created:** 2026-12-13 19:18:38 EST · **Closed:** 2026-12-14 00:17:26 EST
**Plan:** [202612/multi\_project\_tags.md](https://github.com/sase-org/sase--plans/blob/main/202612/multi_project_tags.md)

## Description

counts: one side-effect-free slot planner feeds the submit chooser, composer border, launch toast, approval preview, provider guard, and max_slots, replacing today's wrong counts.

## Notes

[2026-12-14T05:16:52Z · sase-1xx.6] PROPOSED FOLLOW-UP: Typed admission merges fan-out branches into one unit — prepare_typed_launch_plan always passes launch_kind="multi_prompt", so "%if:: ... %{%m:opus | %m:sonnet} do x" becomes one unit "%model:sonnet %{ | } do x" and %repeat is dropped. Project splits are already handled by split_unit_by_project. Approvals without %if/%proc no longer hit this: a fan-out now skips the typed plan and goes to the ordinary launcher. Prompts that do use %if or %proc still do, so phase launch should cover models and %repeat beside %if.

[2026-12-14T05:16:58Z · sase-1xx.6] PROPOSED FOLLOW-UP: A prompt that starts with a code fence loses the fence — the default #git:home is inserted on the fence line ("#git:home ```"), so %{a | b} inside it fans out for real. The count matches what launches. Same prefix writers as the follow-up on sase-1xx.3 about %m:%{opus #git:home | sonnet}.

[2026-12-14T05:17:04Z · sase-1xx.6] PROPOSED FOLLOW-UP: About 20 TUI screenshots drift on a clean cb14d73d62 — agents_jump_panel_*, agents_deck_*, agents_tribe_panel_prompts_*, agents_runner_slot_waits*, agents_waiting_session_child, agents_archive_help, config_center_statistics_help, question_copy_panel_*; test_agent_session_conversation_monitor_phase_png_snapshot also fails there. I left all of them unchanged.

[2026-12-14T05:17:09Z · sase-1xx.6] PROPOSED FOLLOW-UP: Deploy the generated /sase_run skill after this lands — its max_slots advice now says number of agents, not number of segments (src/sase/macros/skills/sase_run.md). Needs sase skill init --force from a clean merged tree.

[2026-12-14T05:17:15Z · sase-1xx.6] For phases launch and composer. CONTRACT: plan_launch_slots(prompt, approval=False) in src/sase/agent/launch_slots.py returns LaunchSlotPlan (slots, agent_count, proc_count, workspaces, models, exact) and raises the launch error. It reaches clusters through _expand_macro_swarms_with_metadata and plan_prompt_fanout_variants, so rewriting there makes every count right; tests/test_launch_slots.py has a parity harness (test_count_is_the_number_of_agents_launched) to add cluster rows to. Planning runs inside read_only_expansion() (sase/macro/read_only.py): no $(command), no name allocation, macro errors raise. TUI wording lives in src/sase/ace/tui/launch_count.py. Visual tests hold the border count still through a conftest fixture; a snapshot of it calls bar._request_launch_count() and waits for bar._launch_count. Border and chooser PNGs are left to phase composer, as planned.

[2026-12-14T05:17:26Z · sase-1xx.6] One read-only planner (src/sase/agent/launch_slots.py) now feeds the submit chooser, composer border, launch toast, Prompt Inputs button, approval preview, provider guard, and max_slots. Verified: for 14 prompt shapes the planned count equals the agents a real launch spawns (stubbed spawn), e.g. 4 for 2 projects x 2 models and 3 for the plan's '%{a | b} +sase x --- +sase y' row, which used to show 2. Planning runs no $(command), and a count one could raise reads 'at least N'. Approval headings name each agent's own project. Also fixed: an approved fan-out ran merged (both projects' agents in one) because of typed units, so it now goes to the ordinary launcher with rollback; and a plain %hold prompt failed to launch as if it had %repeat. The stack title and pane separators now say 'prompts', since one prompt can start several agents. sase tool run check passed (511b255fc3efed8fc8ac143532dd27a7). 27 screenshots updated for that label change only.

## Dependencies

- **Depends on:** [sase-1xx.3](sase-1xx.3.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [sase-1xx.7](sase-1xx.7.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xx.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.6/README.md) | [sase-1xx.6](sase-1xx.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a7e4255`](https://github.com/sase-org/sase/commit/a7e4255880cf313526e9ddd066637b31cd816a9f) | feat(launch): show the true agent count before launch | [sase-1xx.6](sase-1xx.6.md) | 2026-12-14 00:19:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xx.5][1] | sibling scope | 1 |
| read-by | [agent:sase-1xx.6][2] | Need the phase scope and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.6/README.md

<!-- sase:referenced-by:end -->
