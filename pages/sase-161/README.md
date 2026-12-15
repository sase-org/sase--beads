# Bead: sase-161 — Extend the missing\_gate\_shell\_row guard from custom gates to built-in shell-backed gate kinds

[Bead Pages](../README.md) / sase-161

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-14n.15.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md) · **Size:** medium
**Created:** 2026-09-21 20:25:24 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-14g][1] | sase-14g is the rowless-gate bug this guard hardens against |
| related | [bead:sase-1el][2] | Scope of the missing_gate_turn_row guard that refused the agent's gate-turn creation |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-14g/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1el/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-14n.15.3 (PROPOSED FOLLOW-UP note #1) and filed by the sase-14n.15 land agent.

c6807d24c made `validate_gate_spec` (src/sase/notification_gates/validation.py) raise `missing_gate_shell_row` when a spec with a `shell` block reaches `notification_gates.service.create_gate` without `shell_row_managed=True`. The gate-shell transaction (`sase.gate_shell.transaction._spec_from_request`) is the only production caller that sets that marker. The guard is limited to `adapter.kind == "custom"`.

The gap: a direct `create_gate` call with a shell block on a built-in shell-backed kind (sudo, plan, question, HITL, launch) still succeeds and records `continuation_mode="gate_shell"` without a gate-shell row, so the gate is missing from `sase gate list`. sase-14n.15.3 checked every src caller and found that each one either routes shell specs through `create_gate_shell` or passes shell-free specs, so production is covered today. Only a new direct caller would reintroduce the sase-14g failure.

Remediation: drop the `kind == "custom"` restriction, or extend the guard to every kind whose spec carries a shell block. Migrate the built-in-kind tests that call `create_gate` directly with shell specs so they go through `create_gate_shell`, or have them set `shell_row_managed` explicitly when they build their own rows.

---

\## Feature proposal

Refuse rowless shell-bearing create_gate calls for every gate kind, not just custom, and migrate the built-in-kind tests to create_gate_shell

sase-14n.15.3 limited the guard to kind=custom so the phase stayed medium and the built-in gate suites stayed green; production callers are already covered, so this is hardening rather than a fix for sase-14g

## Notes

[2026-09-27T10:34:35Z · sase-1ab.9] Renamed identifiers (epic sase-1ab): missing_gate_shell_row guard and "shell-backed gate" wording are now missing_gate_turn_row / "turn-backed gate" (turn block, turn_row_managed).

[2026-09-27T11:20:56Z · sase-1ab.9--1] sase-1ab.9 audit-deploy rename note: missing_gate_shell_row is now missing_gate_turn_row (src/sase/notification_gates/validation.py); the guarded spec key is the turn block with turn_row_managed (was shell block / shell_row_managed); "shell-backed" reads "turn-backed"; the gate-shell transaction is sase.gate_turn.transaction.create_gate_turn.

## Lineage

```mermaid
flowchart TD
    n0["sase-161: Extend the missing_gate_shell_row guard from custom gates to built-in shell-backed gate kinds [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ab.9--1][1] | audit-deploy: need bead body to note renamed turn identifiers | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ab.9.md

<!-- sase:referenced-by:end -->
