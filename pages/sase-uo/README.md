# Bead: sase-uo — Retire gate\_shell\_handoff

[Bead Pages](../README.md) / sase-uo

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `gate_shell_handoff`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ud.10](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-ud.10.md) · **Size:** small
**Created:** 2026-08-26 23:11:59 EDT · **Closed:** 2026-08-27 23:39:14 EDT

## Flag

- **Key:** `gate_shell_handoff`
- **Remove by date:** `2026-11-24`
- **Remove by release:** `v0.18.0`
- **Due states:** `live`, `soon`, `due`

## Description

A /sase_questions or /sase_plan gate becomes a gate shell in the asking agent's family: the asking agent ends as DONE, the gate shell owns the QUESTION/TALE status, and answering it launches the follow-up agent.

---

\## Feature flag `gate_shell_handoff` · beta

- **On:** A /sase_questions or /sase_plan gate becomes a gate shell in the asking agent's family: the asking agent ends as DONE, the gate shell owns the QUESTION/TALE status, and answering it launches the follow-up agent.
- **Off:** The asking agent stays alive and blocks in wait_for_gate until the gate settles, then continues in-process as its own successor.

**Remove when:** Both migrations have soaked and the plan and question flows have been exercised end to end on the enabled branch.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-08-28T03:39:14Z · sase-ud.13.1.3.1.4--8] Flag removed: the gate-shell handoff path is unconditional, the registry definition is gone, and no live FeatureFlag.gate_shell_handoff references remain.

## Lineage

```mermaid
flowchart TD
    n0["sase-uo: Retire gate_shell_handoff [closed]"]
```
