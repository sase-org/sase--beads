# Bead: sase-26d — sase-bob: three research capture e2e cases still expect the old list of bob calls

[Bead Pages](../README.md) / sase-26d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-25r.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 21:16:25 EST

## Description

Proposed by `sase-25r.1.3` (note 2) and reproduced by the `sase-25r.1` land agent. That epic did not cause it: the phase saw the same failures on clean sase-bob `fe6c1e8`, before its first commit.

All three cases of `test_research_highlights_captures_only_canonical_adds_once` in `tests/e2e/test_real_sase_capture.py` fail. They expect exactly three bob calls: `ref show`, `ref create --help`, `ref create`. The real capture script now makes two more, starting with `bob agents show -a <publisher> -f json`.

Cause: chezmoi `f9f54577` (2026-12-27) made `home/bin/executable_bob_research_capture` look up the agent note, to link a report's reading task to the task that asked for it. The test was not updated.

Fix: teach the fake bob in `tests/e2e/real_sase_capture.py` to answer `agents show`, and update the expected call list. Add a case where the agent note names a task, so the new link is covered as well.

To run it, follow `tests/e2e/README.md`. It needs a debug bob and the chezmoi checkout.

---

\## CI failure

- **Node:** `tests/e2e/test_real_sase_capture.py::test_research_highlights_captures_only_canonical_adds_once`

All three cases fail every time, on clean fe6c1e8 and on 6106921, because the expected list of calls is out of date.

## Lineage

```mermaid
flowchart TD
    n0["sase-26d: sase-bob: three research capture e2e cases still expect the old list of bob calls [open]"]
```
