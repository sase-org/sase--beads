# Bead: sase-22u — sase-bob: six test\_macro\_workflow tests fail on apollo but pass in CI

[Bead Pages](../README.md) / sase-22u

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-229.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.land/README.md) · **Size:** large
**Created:** 2026-12-22 00:54:58 EST

## Description

Proposed by sase-229.6 (note #1); reproduced by the sase-229 land agent on apollo at sase-bob 8241452. The phase saw six failures in this file on clean base 4061216, so the epic did not cause this.

Six of the twelve tests in `tests/test_macro_workflow.py` fail on apollo and pass in GitHub CI (run 50960988882 does not list them):

- `test_bind_expand_and_record_a_return`
- `test_the_pasted_link_form_binds_the_same_task`
- `test_finally_marks_a_failed_run`
- `test_an_unbound_run_skips_the_post_steps`
- `test_a_missing_bob_never_blocks_the_launch`
- `test_a_hostile_snapshot_stays_quoted`

Two of them get outcome `already_bound` where they expect `task_closed` and `bob_missing`. That suggests the bind step sees state from outside the test. Clearing every `SASE_*` variable did not help (6 failed, 6 passed), so the source is something else on the host. The root cause is not known.

Test setup: source sase ea3c620809, sase-core-rs 0.46.14, with the sase-bob entry points registered.

---

\## Bug

- **Location:** `sase-bob tests/test_macro_workflow.py`

On apollo, with sase from source and sase-bob installed, run pytest tests/test_macro_workflow.py: 6 failed, 6 passed.

## Lineage

```mermaid
flowchart TD
    n0["sase-22u: sase-bob: six test_macro_workflow tests fail on apollo but pass in CI [open]"]
```
