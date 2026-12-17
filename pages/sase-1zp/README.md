# Bead: sase-1zp — test\_config\_local\_trust\_macro\_enforcement.py: 10 tests see no acknowledgment under the loaded check lane, pass solo

[Bead Pages](../README.md) / sase-1zp

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zk.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.land/README.md) · **Size:** large
**Created:** 2026-12-16 21:46:35 EST

## Description

\## Flake report

- **Test:** `tests/test_config_local_trust_macro_enforcement.py::test_acknowledged_local_bash_macro_runs`
- **Repro:** `sase tool run check (loaded scoped/full lane); isolated: .venv/bin/python -m pytest tests/test_config_local_trust_macro_enforcement.py`

Phase sase-1zk.7 (gate-decisions) ran `sase tool run check` (ToolRun db28b6570c8f61ce325fb827d903f8a3,
workspace sase_12, tree based on 94c3dad407 plus the phase's gate changes). The test lane reported 10
failures, all in `tests/test_config_local_trust_macro_enforcement.py`:
test_acknowledged_local_bash_macro_runs, test_change_after_ack_blocks_local_executable,
test_revoke_blocks_and_revalidation_skips_execution, test_python_step_revalidates_before_dispatch,
test_load_project_local_macros_filters_executable, test_macro_loader_retains_snapshot_when_file_and_ack_change,
test_approved_sparse_override_composes_with_lower_workflow, test_approved_sparse_steps_keep_config_list_precedence,
test_embedded_pre_and_post_steps_keep_child_trust, and test_parallel_embedded_post_steps_keep_child_trust_after_revoke.
The phase reported the symptom as "no-acknowledgment trust skips": the local executable macros
were treated as unacknowledged.

The same file passes solo, at -n 4, and with the gate and escalation neighbor files, on both the base
and the patched trees. The phase touched no config-trust code, so this is a full-lane order or
environment interaction, probably shared trust-store or ack state leaking between tests in one
worker. Seen once in the loaded check lane. Serial and small-parallel reruns pass.

## Lineage

```mermaid
flowchart TD
    n0["sase-1zp: test_config_local_trust_macro_enforcement.py: 10 tests see no acknowledgment under the loaded check lane, pass solo [open]"]
```
