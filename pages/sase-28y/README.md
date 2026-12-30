# Bead: sase-28y — sase-bob: the real mirror proof finds a note path in the preview JSON

[Bead Pages](../README.md) / sase-28y

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-282--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-282.md) · **Size:** large
**Created:** 2026-12-30 06:45:09 EST

## Description

`test_real_mirror_tooling_proofs_cover_flicker_claim_edges_and_digest` fails in the last check of `tests/e2e/real_sase_mirror_proofs.py` (line 702):

    AssertionError: flicker cli leaked forbidden marker 1

Marker 1 is `areas/`. So the JSON that the proof collects as `flicker cli` has a note path outside the parts that `without_task_header` and `without_part_header` take out. The cause is not known. A newer field of that JSON may hold the path on purpose, and then the proof has to allow it. If not, a path reaches a place that promises none. Find out which field it is before changing the test.

The checks after this one never run while it is red: the ledger, claim result, notes, gates, CLI errors, and logs.

To run it, follow `tests/e2e/README.md` with `BOB_E2E_BIN`, `SASE_PYTHON_PATH` and `SASE_RUST_CORE_PATH` set. Found while testing `sase-282`, which did not cause it.

---

\## CI failure

- **Node:** `tests/e2e/test_real_sase_mirror.py::test_real_mirror_tooling_proofs_cover_flicker_claim_edges_and_digest`

It failed with the same message on clean 7fae0dc, in a separate copy with its own venv, and on the tree of sase-282, each time as the only test selected.

## Lineage

```mermaid
flowchart TD
    n0["sase-28y: sase-bob: the real mirror proof finds a note path in the preview JSON [open]"]
```
