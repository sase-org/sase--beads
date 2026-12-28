# Bead: sase-26e — sase-bob: the real privacy proof stops because its research request has no lead agent

[Bead Pages](../README.md) / sase-26e

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-25r.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.land/README.md) · **Size:** large
**Created:** 2026-12-27 21:16:38 EST

## Description

Proposed by `sase-25r.1.3` (note 2) and reproduced by the `sase-25r.1` land agent. That epic did not cause it: the phase saw the same failure on clean sase-bob `fe6c1e8`, before its first commit.

`test_real_privacy_sentinels_cover_return_redo_grants_and_logs` stops in `run_privacy_proofs` (`tests/e2e/real_sase_privacy.py:1423`):

    private research lead mismatch: request='', workers=[<clan>.cdx, <clan>.cld, <clan>.final]

The proof reads `lead_agent` of the private research request and expects the `.final` worker. The request has no lead agent. The cause is not known. The request list is read once, before the launch, so the check may use a stale copy. Or dispatch no longer records the lead of a research run, which would be a real defect. Find out which one before changing the test.

This matters because the proof stops here, so its later checks never run. Those are the redo, grant and log checks for private text.

To run it, follow `tests/e2e/README.md`. It takes about a minute.

---

\## CI failure

- **Node:** `tests/e2e/test_real_sase_privacy.py::test_real_privacy_sentinels_cover_return_redo_grants_and_logs`

It fails with the same message on clean fe6c1e8 and on 6106921, also when it is the only test selected.

## Lineage

```mermaid
flowchart TD
    n0["sase-26e: sase-bob: the real privacy proof stops because its research request has no lead agent [open]"]
```
