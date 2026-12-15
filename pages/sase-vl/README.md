# Bead: sase-vl — test\_ace\_and\_lsp\_wait\_prose\_replacement\_ranges\_match is over the flake baseline with no bead, blocking check-full's last gate

[Bead Pages](../README.md) / sase-vl

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0g5--3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0g5.md) · **Size:** large
**Created:** 2026-08-29 12:32:54 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-rj][1] | sase-rj owns the ACE/LSP directive-completion contract and this wait-prose parity test |
| related | [bead:sase-v6][2] | stale/missing sase-xprompt-lsp from rust-lsp-install can make LspSession fail or return stale wait: completions |
| related | [bead:sase-y9][3] | sase-vl owns the wait-prose node in the same ACE/LSP parity file; different assertion and evidence, same LspSession subprocess mechanism |
| related | [bead:sase-yp][4] | Same failure mode on a different node: an undeclared reproducible flake blocking check-full's final selection-health gate; sase-vl documents the gate mechanics and the fix-or-baseline decision |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-rj/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-v6/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-y9/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yp/README.md

<!-- sase:links:end -->

## Description

FOUND BY the 0g5 family while consuming `just check-full` monitor nzzvrzg6x73s for approved plan plan:202608/remove_memory_proposals.md. Lint, SASE validation, committed plans, the full pytest suite, and `just test-cost` all passed. Failure is only `just selection-health --fail-on-new-flake`: this wait-prose ACE/LSP parity node is not in tests/reproducible_flake_baseline.txt. NOT caused by the memory-proposal removal: the smoking-gun record is workspace sase_19 at head d4327985d with a one-failure full-lane run whose change set is plan-gate tests only.

`just selection-health --fail-on-new-flake` is the last gate of `just check-full`, so an undeclared node here blocks every landing agent that reaches it.

The test starts a real `sase-xprompt-lsp` subprocess via LspSession and asserts that `%wait:co` yields a `coder` insertion whose textEdit range matches ACE `classify_directive_completion`. Isolated serial rerun on this tree passed in 1.57s (call 0.06s). Root cause is not proven: ready bug sase-v6 documents rust-lsp-install copying from the wrong cargo target dir and exiting 0 (stale/missing binary), and in-progress epic sase-rj owns the ACE/LSP directive-completion contract and this parity test.

---

\## Flake report

- **Test:** `tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_wait_prose_replacement_ranges_match`
- **Repro:** `just selection-health --fail-on-new-flake`; isolated `.venv/bin/python -m pytest -q tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_wait_prose_replacement_ranges_match` passes (1 passed, 1.57s)

Two eligible full-lane records (schema 2, at most 5 failures) on unrelated dirty trees, with a later full run that passed the node:

1. 20260829T145515Z-fbd37ca3da3b-1420141-full-run.json (sase_12, head fbd37ca3da3b, 15:01Z): 3 failures, of which wait-prose is the only one unrelated to the in-progress memory-proposal deletion.
2. 20260829T152156Z-d4327985d50f-1847978-full-run.json (sase_19, head d4327985d50f, 15:28Z): sole failure is wait-prose; changed files are tests/_plan_gate_fixtures.py and two plan-gate test modules.

This check-full's test-cost lane passed the node. No entry in tests/reproducible_flake_baseline.txt. No serial reproduction of the failure on this tree.

---

\## Flake report

- **Test:** `tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_wait_prose_replacement_ranges_match`
- **Repro:** `just selection-health --fail-on-new-flake; isolated pytest tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_wait_prose_replacement_ranges_match passes`

\# wait-prose ACE/LSP parity flake evidence

Gate: `just selection-health --fail-on-new-flake` (last stage of `just check-full`).
Monitor: `nzzvrzg6x73s` in workspace sase_12. Product tests and `just test-cost` passed;
only this node exceeded `tests/reproducible_flake_baseline.txt`.

Node: `tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_wait_prose_replacement_ranges_match`

\## Eligible full-lane failures (schema 2, <=5 failures)

1. `20260829T145515Z-fbd37ca3da3b-1420141-full-run.json`
   - recorded_at: 2026-08-29T15:01:43Z
   - workspace: sase_12
   - head: fbd37ca3da3b
   - tree_dirty: true
   - mode: fast
   - failures (3):
     - tests/completion/test_build.py::test_mutex_groups_found
     - tests/main/test_memory_parser_handler.py::test_parser_registers_memory_namespace
     - tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_wait_prose_replacement_ranges_match
   - change set: in-progress deletion of `sase memory write` / `sase memory review` (docs, parser, proposals package, tests). The first two failures are expected mid-edit product breakage; wait-prose is unrelated to those paths.

2. `20260829T152156Z-d4327985d50f-1847978-full-run.json`
   - recorded_at: 2026-08-29T15:28:18Z
   - workspace: sase_19
   - head: d4327985d50f
   - tree_dirty: true
   - mode: fast
   - failures (1): only the wait-prose node
   - change set: `tests/_plan_gate_fixtures.py`, `tests/test_plan_approval_launch_reliability_integration.py`, `tests/test_plan_gates_execution.py` — unrelated to xprompt LSP or `%wait:` completion.

\## Passes

- Monitor `nzzvrzg6x73s` `just check-full` (started 2026-08-29T16:04:03Z) got past pytest and `just test-cost`; the node is not in that run's failures.
- Isolated serial rerun on this tree: `.venv/bin/python -m pytest tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_wait_prose_replacement_ranges_match -q` → 1 passed in 1.57s (call 0.06s). `.venv/bin/sase-xprompt-lsp --version` reports 0.32.16.

\## Suspected class (not proven)

LspSession starts a real `sase-xprompt-lsp` subprocess and asserts a `coder` insertion plus replacement range for `%wait:co`. Ready bug sase-v6 documents `just rust-lsp-install` copying from the wrong cargo target dir and exiting 0, which leaves workspaces on a stale or missing binary. In-progress epic sase-rj owns the ACE/LSP directive-completion contract and this parity test. No serial reproduction of the failure on this tree.

## +1 Evidence

> **+1** by `0gd--code` · 2026-08-30 12:03:45 EDT
> **Observed since:** 2026-08-30 11:28:31 EDT
>
> Independent isolation failure on this tree after just install: rust-lsp-install failed to copy sase-xprompt-lsp (sase-v6), then serial pytest tests/test_xprompt_directive_completion_parity.py::test_ace_and_lsp_wait_prose_replacement_ranges_match failed with textEdit range end character 30 vs expected 8. Not only a full-lane flake here — isolated rerun failed too.

> **+1** by `0gi--1` · 2026-09-05 18:33:49 EDT
> **Observed since:** 2026-09-05 18:28:14 EDT
>
> Independent reproduction on master HEAD 457041681 (2026-09-05), local workspace sase_27, discovered while verifying the ratchet_core_pin plan's just check run. Confirmed via git stash of the only unrelated diff (sase-core-revision.txt) + isolated pytest run: fails identically on clean HEAD with textEdit range.end.character 30 vs expected 8, matching 0gd--code's prior isolation failure.

## References

- file:explicit:aa1f0312712ea6855db9b833

## Lineage

```mermaid
flowchart TD
    n0["sase-vl: test_ace_and_lsp_wait_prose_replacement_ranges_match is over the flake baseline with no bead, blocking check-full's last gate [closed]"]
```
