# Bead: sase-25d — sase-bob: the question e2e case fails because its harness has no fake for bead cancels

[Bead Pages](../README.md) / sase-25d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-254.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-254.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 21:14:37 EST

## Description

Proposed by `sase-254.1.1` (note 1) and reproduced by the `sase-254.1` land agent. That epic did not cause it: the test passes on sase-bob `7fe7966` and fails on every later commit I tried, starting with `0fbc852` (2026-12-24, `sase-249.1.5`), through `5a97f65`.

`tests/e2e/test_questions.py::test_a_question_closed_without_an_answer_fails_then_recovers` fails in both variants. The agent note says `("running", None)` where the test expects `("failed", "no answer")`.

**Cause.** `0fbc852` made harvest ask, before it writes `failed`, whether a person's cancel explains the end of the work (`Harvest._cancel_explains` -> `CancelDesk.follow` -> `sase.inspect`). In this suite the beads are fake, but `tests/conftest.py::_no_bead_cancels` skips tests marked `e2e`, so the real SASE is asked about a bead it does not have. It raises `SaseApiError: sase bead_inspect_agents failed (AssertionError)`, and harvest leaves the request for the next tick every time. I confirmed this by logging `CancelDesk.follow` during the test. Production is not affected.

**Fix.** Give the e2e `Suite` harness a cancel fake whenever it uses the fake SASE adapters, for example `tests/fakes/fake_cancels.py`. Keep the real probe for the `test_real_sase_*` cases. Then run the other e2e files that expect a `failed` note.

**Reproduce** (about 9 seconds): `BOB_E2E_BIN=<absolute path of a bob> pytest -m e2e tests/e2e/test_questions.py`. It also fails with an empty HOME, so it is not the host-config leak of `sase-22u`.

---

\## CI failure

- **Node:** `tests/e2e/test_questions.py::test_a_question_closed_without_an_answer_fails_then_recovers`

It fails in both variants on all eleven commits from 0fbc852 to 5a97f65 that were tried, and passes on 7fe7966, the commit before.

## Lineage

```mermaid
flowchart TD
    n0["sase-25d: sase-bob: the question e2e case fails because its harness has no fake for bead cancels [open]"]
```
