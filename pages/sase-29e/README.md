# Bead: sase-29e — Accept \<N\>x multipliers in the approval dialog's capacity field

[Bead Pages](../README.md) / sase-29e

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-298--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-298.md) · **Size:** large
**Created:** 2026-12-30 12:16:53 EST

## Description

The plan and epic approval dialog (`src/sase/ace/tui/modals/approve_options_modal.py`,
lines 121 and 329) and its gate accept only a positive integer capacity, through
`validate_queue_capacity`. `sase bead work -c 0.6x` and `%q:0.6x` both accept a
multiplier of the machine limit.

`QueueCapacityMultiplier`, `validate_queue_capacity_or_multiplier` and
`build_epic_launch_argv` already carry a multiplier for the epic launch. What is left is
the dialog input and its hint, the integer-only gate schema in the `_plan_gate_*.py` and
`_plan_approval_*.py` modules, how the approval response stores the value, and the
capacity set for a tale's coder. `docs/reference/work-units/bead-tui.md` says the field
takes a positive integer and would change too.

---

\## Feature proposal

The capacity field in the plan and epic approval dialog accepts <N>x (for example 0.6x) as well as a whole number, for epic launches and for tale coders.

The approved sase-298 plan covers only the CLI option. The dialog has its own integer-only gate schema and also sets tale coder capacity.

## Lineage

```mermaid
flowchart TD
    n0["sase-29e: Accept &lt;N&gt;x multipliers in the approval dialog's capacity field [open]"]
```
