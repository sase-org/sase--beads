# Bead: sase-15s — Toggling auto-approve off in the TUI does not stop an already-running bare-%auto agent from auto-approving

[Bead Pages](../README.md) / sase-15s

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ov--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ov.md) · **Size:** small
**Created:** 2026-09-21 18:09:17 EDT · **Closed:** 2026-10-08 14:37:06 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/auto_p0_safety_tales.md][1] | The live_meta phase makes the A toggle truthful |
| related | [bead:sase-11g][2] | Shared %auto state concern: 11g covers continuation launches dropping launch-authored %auto state, 15s covers the live runner env surviving a TUI toggle-off |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/auto_p0_safety_tales.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-11g/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/main/plan_approve_handler.py:get_auto_plan_approval_action/is_auto_approve_active consult SASE_AGENT_AUTO_APPROVE env before agent meta; env set at src/sase/axe/run_agent_runner_launch.py:259`

Launch an agent with bare %auto, then on the Agents tab select the RUNNING row and press A to toggle off. agent_meta.json loses approve and the prompt loses the %auto line, but the live runner process still has SASE_AGENT_AUTO_APPROVE=1 in its environment, so get_auto_plan_approval_action()/is_auto_approve_active() keep returning approve for its next plan. Confirmed by code inspection during the Agents-tab A-toggle implementation (plan 202609/agents_a_key_bare_auto_toggle.md); the deleted menu Disable path had the same limitation.

Users toggling auto-approve off mid-run get a disabled row/toast while the agent's next plan is still auto-approved; the TUI state lies about the runner.

## Notes

[2026-10-08T18:37:06Z · sase-1id.2--1] bare-%auto launch plus A toggle-off now parks the next plan/question gate: readers in src/sase/main/plan_approve_handler.py consult only live agent_meta.json and ignore the env snapshot; runner write-backs overlay live auto keys via overlay_live_auto_keys in src/sase/axe/agent_meta.py applied in run_agent_runner_launch.py, run_agent_workspace_identity.py, run_agent_runner_setup_linked_repos.py, run_agent_markers.py and run_agent_wait_markers.py; post-wait re-exec reconciles the prompt from live meta in run_agent_runner_refresh.py; docs/configuration.md env rows updated. Verified by 16 passing tests in tests/test_plan_auto_live_meta.py plus green neighbors (17 passed) and check run d415d1459f61dafffb62b448ff225207 triaged no_new_failures (63 KNOWN pre-existing, base-reproduced).

## Lineage

```mermaid
flowchart TD
    n0["sase-15s: Toggling auto-approve off in the TUI does not stop an already-running bare-%auto agent from auto-approving [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.0m.cld][1] | Identify existing %auto task beads that the recommended autonomy epics should absorb | 1 |
| read-by | [agent:research.0m.final][2] | Check status/scope of %auto-related task beads to decide which belong in pre-epic tales vs epics | 1 |
| read-by | [agent:sase-1id.2--1][3] | need task scope for close note | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0m.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0m.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1id.2.md

<!-- sase:referenced-by:end -->
