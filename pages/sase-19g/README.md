# Bead: sase-19g — test\_shell\_block\_custom\_gate\_registers\_and\_lists\_row\_end\_to\_end fails whenever the suite runs inside a finalizer-owned turn: tests/conftest.py never scrubs SASE\_FINALIZER\_OWNED\_TURN

[Bead Pages](../README.md) / sase-19g

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0rv.w0--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0rv.w0.md) · **Size:** small
**Created:** 2026-09-25 12:37:07 EDT · **Closed:** 2026-10-26 13:48:33 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-16c][1] | Same class of defect: a child process inherits the launching agent/monitor's SASE_* environment (there SASE_MONITOR_ID) and behaves as if it were that owner |
| related | [bead:sase-1np][2] | Same class: tests/conftest.py does not scrub an ambient agent env var (SASE_FINALIZER_OWNED_TURN there); a shared scrub list would fix both |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16c/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1np/README.md

<!-- sase:links:end -->

## Description

Found by the agent repairing a rebase conflict in a host finalizer-owned turn, while running the diff-scoped test lane (`just test-scoped`, which escalated to the full suite: 47432 passed, 1 failed).

Root cause: `create_gate_shell` in `src/sase/gate_shell/transaction.py` refuses with `GateShellError` whenever `SASE_FINALIZER_OWNED_TURN` is truthy in the process environment (`_finalizer_owned_turn_is_active`, line ~441). The test suite never scrubs that variable: `tests/conftest.py` has no `SASE_FINALIZER_OWNED_TURN` handling, so any test process launched from inside a finalizer-owned turn inherits `SASE_FINALIZER_OWNED_TURN=1` from the agent shell. Sibling tests already work around this one at a time (`monkeypatch.delenv(SASE_FINALIZER_OWNED_TURN_ENV, raising=False)` in `tests/gate_shell/test_transaction_gate_intent.py:166`, `tests/test_finalizer_declaration_channel_recovery.py:112`, `tests/test_finalizers_commit_repair_prompt.py:140`), but `test_shell_block_custom_gate_registers_and_lists_row_end_to_end` does not.

Suggested fix: scrub `SASE_FINALIZER_OWNED_TURN` (and `SASE_FINALIZER_PLAN_DIGEST`) in a shared autouse fixture in `tests/conftest.py`, so no test depends on the launching shell's finalizer state, then drop the now-redundant per-test `delenv` calls only where they add nothing (the tests that assert the guard set the variable explicitly and are unaffected). Check whether other tests that reach `create_gate_shell` (question_shell, plan_shell, gate e2e) are exposed the same way; only this one failed in the run above.

---

\## Bug

- **Location:** `tests/gate_shell/test_model_shell.py::test_shell_block_custom_gate_registers_and_lists_row_end_to_end (env guard: src/sase/gate_shell/transaction.py _finalizer_owned_turn_is_active; missing scrub: tests/conftest.py)`

Run `SASE_FINALIZER_OWNED_TURN=1 .venv/bin/python -m pytest tests/gate_shell/test_model_shell.py -q -n0`: 1 failed, 11 passed, with GateShellError 'gate shells cannot be created from a host finalizer turn'. The same command with SASE_FINALIZER_OWNED_TURN unset: 12 passed. Any agent that runs `just test-scoped` or `just check` from a finalizer-owned turn (for example a commit-conflict repair turn) hits it because the agent shell exports the variable.

A spurious red test on every verification run launched from a finalizer-owned turn, e.g. the built-in commit conflict-repair turn, where a failing required gate cannot be waved through. It looks like a product regression, so the repairing agent has to prove it is environmental. It does not affect runs outside such turns.

## Notes

[2026-09-27T11:21:24Z · sase-1ab.9--1] sase-1ab.9 audit-deploy rename note: create_gate_shell is now create_gate_turn (src/sase/gate_turn/transaction.py:95, GateTurnError in src/sase/gate_turn/models.py); tests/gate_shell/test_transaction_gate_intent.py moved under tests/gate_turn/; "agent shell" (Unix environment of an agent process) now reads "SASE agent process". SASE_FINALIZER_OWNED_TURN is unchanged.

[2026-10-26T17:48:33Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 2cae86a1aa (2026-10-17) added SASE_FINALIZER_OWNED_TURN to the shared autouse env scrub in tests/_conftest_environment.py:439. The renamed node tests/gate_turn/test_model_turn.py::test_turn_block_custom_gate_registers_and_lists_row_end_to_end passes today with SASE_FINALIZER_OWNED_TURN=1 exported.

## +1 Evidence

> **+1** by `sase-1kj.8.1.land` · 2026-10-13 21:50:35 EDT
> **Observed since:** 2026-10-13 21:37:20 EDT
>
> Additional independent impact found while landing sase-1kj.8.1: later phase-attributed ToolRun f85ceff9dc8b864503dedc497ce70514 has 267 failures/55337 passes, with widespread start_monitor and turn-handoff refusal errors from SASE_FINALIZER_OWNED_TURN inheritance. Example tests/fakey/test_monitor_capacity_e2e.py::test_weight_two_land_agent_session_retains_one_claim_through_real_dispatch_and_delayed_child_bootstrap fails in refuse_finalizer_owned_monitor_start before monitor creation. The earlier ordinary phase ToolRun 3652943e582592c9f19aec77808f3907 has only five failures, none this guard. Matches this missing shared test-env scrub defect; no new task. This observation classifies the guard-error cluster, not every one of the later 267 failures.
>
> **References:** file:explicit:405b9f024864d71654e1cb54

> **+1** by `sase-1le.20.1.land` · 2026-10-16 21:41:44 EDT
> **Observed since:** 2026-10-16 20:52:54 EDT
>
> Relayed by the sase-1le.20.1 land agent from phase sase-1le.20.1.13 notes #8, #10, #11: conflict-repair checks inside a host finalizer-owned turn inherited SASE_FINALIZER_OWNED_TURN=1. ToolRun 8b34b956b2d88ceb3905fccb684a9bb3 ran the full non-visual lane with 267 failures, and at least 189 traceback groups showed the host-finalizer monitor/handoff refusal. Later ToolRuns 4d7b37b2ae99474423e85239f2940896 and 72173c00dfb97df6d165af7a2156a6e4 failed the same way, for example tests/monitor/test_monitor_tool_wrap.py::test_verify_true_becomes_named_check_run refusing monitor start. Scope is wider than gate shells: monitor and plan handoffs refuse too, so the shared conftest scrub should cover every SASE_FINALIZER_* guard.

## References

- file:explicit:405b9f024864d71654e1cb54

## Lineage

```mermaid
flowchart TD
    n0["sase-19g: test_shell_block_custom_gate_registers_and_lists_row_end_to_end fails whenever the suite runs inside a finalizer-owned turn: tests/conftest.py never scrubs SASE_FINALIZER_OWNED_TURN [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ab.9--1][1] | audit-deploy: need bead body to note renamed turn identifiers | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ab.9.md

<!-- sase:referenced-by:end -->
