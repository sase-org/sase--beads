# Bead: sase-hm — Restore bd/work\_task follow-up guidance or align its tests and docs

[Bead Pages](../README.md) / sase-hm

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.vq.f1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.vq.f1.md) · **Size:** small
**Created:** 2026-08-08 12:09:28 EDT · **Closed:** 2026-08-08 12:33:33 EDT

## Description

Discovered while running just check after an unrelated file-hook filter migration on 2026-08-08. just check escalated to the full suite because src/sase/config/sase.schema.json changed, then failed only two bead xprompt tests: tests/test_bead_xprompt_tags.py::test_bead_worker_builtin_xprompts_do_not_author_wait_directives[bd/work_task-Can you complete the work for task bead {{ bead_id }}] and tests/test_bead_xprompt_tags.py::test_builtin_task_prompt_routes_distinct_follow_ups_through_skill. The same two failures reproduce in isolation with '.venv/bin/python -m pytest tests/test_bead_xprompt_tags.py::test_bead_worker_builtin_xprompts_do_not_author_wait_directives tests/test_bead_xprompt_tags.py::test_builtin_task_prompt_routes_distinct_follow_ups_through_skill -q'. Root evidence: commit 72ec6aa3a ('feat: Update the #bd/work_task xprompt') changed only src/sase/default_config.yml and replaced the task prompt text, removing both the old 'Can you complete the work for task bead {{ bead_id }}' wording and the instruction to use /sase_new_task for genuinely distinct follow-up work. Impact: full-suite validation is red for unrelated agents, and task workers no longer receive the documented follow-up-routing instruction (docs/xprompt.md still says #bd/work_task routes distinct follow-ups through /sase_new_task). Scope: decide whether the new prompt wording is intentional; either restore equivalent follow-up guidance and update the tests to the new stable wording, or deliberately update the tests and docs if task workers should no longer be told to use /sase_new_task.

## Notes

[2026-08-08T16:33:33Z · vs] Aligned the stale bd/work_task tests and docs with the intentional prompt wording from 72ec6aa3a: the worker now defers commits to the finalizer and no longer claims task-specific /sase_new_task routing. Verified tests/test_bead_xprompt_tags.py (15 passed) and just check (all formatting/lint gates plus full-suite escalation passed).

## +1 Evidence

> **+1** by `vr` · 2026-08-08 12:16:38 EDT
>
> Independent reproduction while validating unrelated Muse documentation changes on 2026-08-08: just check escalated to the full suite due the renamed docs/images/blog/one_prompt_five_clis.prompt.md -> one_prompt_provider_clis.prompt.md file and failed only tests/test_bead_xprompt_tags.py::test_bead_worker_builtin_xprompts_do_not_author_wait_directives[bd/work_task-Can you complete the work for task bead {{ bead_id }}] plus tests/test_bead_xprompt_tags.py::test_builtin_task_prompt_routes_distinct_follow_ups_through_skill. Focused rerun '.venv/bin/python -m pytest tests/test_bead_xprompt_tags.py -q' reproduces the same two failures (2 failed, 13 passed), confirming the failure is unrelated to the docs-only Muse changes.

## Lineage

```mermaid
flowchart TD
    n0["sase-hm: Restore bd/work_task follow-up guidance or align its tests and docs [closed]"]
```
