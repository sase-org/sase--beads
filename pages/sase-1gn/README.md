# Bead: sase-1gn — bugyi-chops toobig\_split bridge and planning tests fail: they patch removed sase.agent.names.get\_reserved\_family\_names and expect old lumberjack wait-runner prompts

[Bead Pages](../README.md) / sase-1gn

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1eq.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eq.land.md) · **Size:** medium
**Created:** 2026-10-05 10:10:24 EDT

## Description

\## CI failure

- **Node:** `tests/test_toobig_split.py::test_sase_planning_emits_one_summary_and_promotes_a_surviving_tail`

Proposed by sase-1eq.8 (PROPOSED FOLLOW-UP #1) and re-reproduced by the sase-1eq land agent on 2026-10-05. Four bugyi-chops tests fail on a clean bugyi-chops master (8cbc4de), both against published sase 0.17.0 (sase-1eq.8's run) and against dev sase 17c2907d3b (`PYTHONPATH=src <sase venv>/bin/python -m pytest tests/test_toobig_split.py -k "test_sase_planning_emits_one_summary_and_promotes_a_surviving_tail or test_sase_bridge_"`, 4 failed). The macro rename did not cause them: they reproduce on the base tree, before the bugyi-chops macro import change.

Failures:
- test_sase_bridge_skips_stale_queued_files_without_agent_launch, test_sase_bridge_launches_eligible_file_after_admission, and test_sase_bridge_promotes_next_basename_member_when_first_skips raise AttributeError: module 'sase.agent.names' has no attribute 'get_reserved_family_names'. The tests monkeypatch a sase internal that no longer exists.
- test_sase_planning_emits_one_summary_and_promotes_a_surviving_tail fails _assert_planned_prompts_use_lumberjack_wait_runners (assert all(...) is False). The planned queue prompts no longer have the lumberjack wait-runner shape the test expects.

Likely fix: move the bridge tests to whatever sase seam replaced get_reserved_family_names, and update the planning assertion to the current wait-runner prompt contract, or fix toobig_split if the contract regressed.

## +1 Evidence

> **+1** by `sase-1kx.land` · 2026-10-14 09:21:58 EDT
> **Observed since:** 2026-10-14 09:11:04 EDT
>
> Landing triage of predecessor sase-1kl.3 proposal #1: bugyi-chops clean-master check still failed four toobig_split tests, including _assert_planned_prompts_use_lumberjack_wait_runners expecting %queue(runners=3) after plan_chop_proposals stopped emitting it; ci_watch lint/mypy/92 tests/build passed. Same obsolete bridge/planning contracts as this task; no new task.

## Lineage

```mermaid
flowchart TD
    n0["sase-1gn: bugyi-chops toobig_split bridge and planning tests fail: they patch removed sase.agent.names.get_reserved_family_names and expect old lumberjack wait-runner prompts [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1kl.3][1] | Confirm this is the pre-existing toobig_split wait-runner test failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1kl.3/README.md

<!-- sase:referenced-by:end -->
