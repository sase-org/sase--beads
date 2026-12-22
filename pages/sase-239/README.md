# Bead: sase-239 — test\_digit\_key\_copies\_marks\_flashes\_and\_updates\_subtitle races flash expiry under load

[Bead Pages](../README.md) / sase-239

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21t.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21t.land/README.md) · **Size:** small
**Created:** 2026-12-22 12:24:34 EST

## Description

Reported in sase-21t.3 #7. Inspect src/sase/ace/tui/modals/question_copy_shelf.py, _QuestionCopyCard.flash and _clear_flash. Stabilize the test by controlling the flash timer or capturing the transition. Preserve coverage for copying, subtitle update, mark and flash. Leave production timing intact.

---

\## Flake report

- **Test:** `tests/ace/tui/test_question_copy_shelf.py::test_digit_key_copies_marks_flashes_and_updates_subtitle`
- **Repro:** `.venv/bin/python -m pytest -q tests/ace/tui/test_question_copy_shelf.py::test_digit_key_copies_marks_flashes_and_updates_subtitle`

Master Gate 50816016611 at 5aeb092e6a job 156826408657 failed once with -copied present and -flash absent, then shard 6 passed on 9430ae78df. Passed serially on 03b6b8beb7 in 0.18s. No intervening changes in this test, the copy shelf or modal copying handler. The card removes -flash on a real 0.8 second timer while the test checks after two pilot pauses. The CI job was not retried.

## Lineage

```mermaid
flowchart TD
    n0["sase-239: test_digit_key_copies_marks_flashes_and_updates_subtitle races flash expiry under load [open]"]
```
