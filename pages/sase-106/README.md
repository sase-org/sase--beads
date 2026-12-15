# Bead: sase-106 — Restore gate creator handoff exports removed by coder-recovery refactor

[Bead Pages](../README.md) / sase-106

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zt.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-zt.land.md) · **Size:** medium
**Created:** 2026-09-13 07:02:52 EDT · **Closed:** 2026-10-26 13:47:53 EDT

## Description

Proposed by sase-zt.5 note #1, independently reproduced during sase-zt landing
at f3a39fa835. Agent-side LaunchApproval writes a pending gate then fails to
import maybe_handoff_gate_from_agent. The direct import alone reproduces it.

Root cause is standalone tale commit 71717d95a0: it replaced the original
creator-handoff implementations in src/sase/gate_shell/handoff.py with new
coder-recovery logic, while src/sase/gate_shell/__init__.py still lazily exports
maybe_handoff_gate_from_agent, will_handoff_gate_to_agent_runner and
GATE_PENDING_MARKER from the replaced module. Production callers remain in
src/sase/agent/launch_request.py, src/sase/main/gate_handler.py and
src/sase/xprompt/workflow_hitl_gate.py. The ImportError occurs outside the
LaunchRequestError handling branch and leaves the pending gate stranded.

Restore the creator-side handoff API in an appropriate module, repair the lazy
exports, and retain the newer coder-recovery API. Verify marker writes,
intentional runner termination, non-agent behavior, failure rollback and all
three real caller paths without terminating the test process. Regression tests
must call the real handoff adapter with only the final termination primitive
controlled, so mocked callers cannot hide missing exports again.

Size medium: the deletion and restoration boundary are known, but the same
creator API has multiple production entrypoints and recovery/rollback behavior
that must be verified together. This predates sase-zt. All-status task searches
and last-week sweep found no duplicate. Active approval/requester epics are
related consumers; the deletion was a separate standalone tale, not their
implementation. Do not broaden this into all gate/remote-approval work.

---

\## Bug

- **Location:** `src/sase/gate_shell/handoff.py and __init__.py; agent/launch_request.py; main/gate_handler.py; xprompt/workflow_hitl_gate.py`

On f3a39fa835, run .venv/bin/python -c "from sase.gate_shell import maybe_handoff_gate_from_agent": ImportError. Original independent runtime report is sase-zt.5 note #1: sase run creates a pending LaunchApproval gate then raises the same ImportError.

Agent-side launch, generic gate and HITL creation cannot cleanly hand off to the gate shell; pending approval bundles can remain after the command crashes.

## Notes

[2026-09-13T11:07:52Z · sase-zt.land] RELATED CONTEXT: active plan sase-xe.16.11.7.14.6.7 and its requester-continuation phase .2 consume the creator handoff API; their code predates the separate 71717d95a0 deletion. Attempted a typed related link, but artifact-link publication exited 1 because the hidden plans clone has uncommitted or untracked changes. The relation was not created (confirmed by show); preserving it in this note. No retry loop or hidden-clone cleanup. Audit reference attachment via sase bead ref add succeeded.

[2026-10-26T17:47:53Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. b9c28f25e8 (2026-09-16, "restore agent-side gate handoff helpers") restored the API, which now lives in src/sase/gate_turn/agent_handoff.py after the gate-turn cutover d5fc75864f. All callers (agent/launch_request.py, main/gate_handler.py, macro/workflow_hitl_gate.py, sudo/cli.py) import from sase.gate_turn, and `from sase.gate_turn import maybe_handoff_gate_from_agent, will_handoff_gate_to_agent_runner` succeeds today.

## +1 Evidence

> **+1** by `sase-zt.6.5.3` · 2026-09-13 17:05:53 EDT
> **Observed since:** 2026-09-13 16:34:46 EDT
>
> Independent reproduction on sase-zt.6.5.3: sase launch request created LaunchApproval launch-17938c72-7a5d-48b4-b010-738ab0c29bce (typed_plan preserved queue_capacity 100/1) then crashed importing maybe_handoff_gate_from_agent from sase.gate_shell. Gate shell sase-zt.6.5.3--gate remained pending; user approve still dispatched. Resume hint: sase gate answer --kind launch --id launch-17938c72-7a5d-48b4-b010-738ab0c29bce --resume

> **+1** by `sase-zw.land` · 2026-09-13 18:30:14 EDT
> **Observed since:** 2026-09-13 18:20:06 EDT
>
> sase-zw landing corroborates proposing phase sase-zw.1 note #2: at main 8f7dad695b, .venv/bin/python -c "from sase.gate_shell import maybe_handoff_gate_from_agent" still raises ImportError. The phase cleanup request custom-68f1bf05-931f-4b34-b58e-036db7d1c9aa was created without shell continuation for that reason. Its later typed response executed only remove_leaked_state, so creator handoff remains a distinct pre-existing defect, not disk epic work.

## References

- file:explicit:49e1cedbfb0962c856bb2e22

## Lineage

```mermaid
flowchart TD
    n0["sase-106: Restore gate creator handoff exports removed by coder-recovery refactor [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-18j.10.2][1] | Need the live candidate shapes used in the sase-191.3 owner probe | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18j.10.2/README.md

<!-- sase:referenced-by:end -->
