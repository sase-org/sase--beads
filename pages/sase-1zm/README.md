# Bead: sase-1zm — Strand recovery counts the planner as last when it copies the coder’s finish time

[Bead Pages](../README.md) / sase-1zm

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1nc](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1nc/README.md) · **Size:** medium
**Created:** 2026-12-16 19:07:39 EST

## Description

The host copies the final member’s done marker to the session root in run_agent_exec_finalize.py. Both last-turn selectors break equal end times by name, so --plan outranks --code. The collector misses the actual keep declaration, and both automatic and manual escalation check the wrong model. Use the final member’s identity consistently for last_turn, its artifact directory, and its declaration. Cover shuffled input, tied plan/code times, and a single-turn session. Keep the existing capability policy.

---

\## Bug

- **Location:** `src/sase/bead/_stranded_facts_beads.py::attach_declared_bead_action and sase-core crates/sase_core/src/stranded_work/classify.rs::newest_agent_member`

Collect sase-1zk.8 with collect_stranded_work_input or model a completed plan and later code turn both ending at 1797465123.688101. Only code declares keep. Plan runs codex/gpt-6.3-astra@xhigh, code runs Muse at @medium. Run reduce_stranded_work and strand_eligibility after grace with the observed @xlarge floor. Plan wins, yielding unclosed and at_or_above_floor. Move only the plan timestamp back 1 ms in memory and recompute the declaration and verdict. Code wins, yielding kept and eligible.

An eligible below-floor coding turn loses automatic recovery, and manual Escalate is disabled. Later phases can wait indefinitely.

## References

- file:explicit:cb90e7103b6e619cd1a27fcc

## Lineage

```mermaid
flowchart TD
    n0["sase-1zm: Strand recovery counts the planner as last when it copies the coder’s finish time [open]"]
```
