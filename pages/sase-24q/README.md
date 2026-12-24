# Bead: sase-24q — test\_quit\_with\_spare\_leaves\_no\_tasks finds an unfinished worker after the app exits in Master Gate

[Bead Pages](../README.md) / sase-24q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-249.1.3.1.land--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-249.1.3.1.land.md) · **Size:** small
**Created:** 2026-12-24 14:31:04 EST

## Description

`test_quit_with_spare_leaves_no_tasks` sometimes finds a Textual worker that has not finished when `app.run_test()` returns. It turns the Master Gate red on commits that have nothing to do with it.

Likely cause: the same teardown race as sase-oz. Its fix (b8559f36f) cancels and awaits the workers inside `AcePage`, but this test runs `AceApp.run_test()` directly, so nothing drains the workers before the assertion. Which worker is late is not known; the assertion does not name it.

Suggested fix: use the same drain here (or go through `AcePage`), and make the assertion name the unfinished workers. Check that the test still fails if the hot spare itself starts a worker, because that is what it is there to catch. Its last line, `assert spare_workers == app.workers or True`, can never fail and should be fixed or removed.

---

\## Flake report

- **Test:** `tests/ace/tui/test_prompt_bar_hot_spare.py::test_quit_with_spare_leaves_no_tasks`
- **Repro:** `pytest tests/ace/tui/test_prompt_bar_hot_spare.py (fails only in a loaded Master Gate shard so far)`

The only failure in four Master Gate runs on four different commits, always `assert all(worker.is_finished for worker in app.workers)` at line 382, right after `app.run_test()` exits:

- 50523353641 on 58138de7af: the same job passed when it was rerun on the unchanged commit (job 155901054493).
- 51469584175 on 5325477262 (shard 7, job 159055371563; another shard failed too).
- 51474948253 on fcc1c34bf9 (shard 7, job 159073468515). The next commit changed only task instructions, and shard 7 passed.
- 51649730733 on f36653c33e (shard 7, job 159656891026): 1 failed, 8425 passed.

Locally on f36653c33e the whole file passed six times out of six, with all six runs going at once. No serial failure is known. The test file last changed in 6320828878.

## Lineage

```mermaid
flowchart TD
    n0["sase-24q: test_quit_with_spare_leaves_no_tasks finds an unfinished worker after the app exits in Master Gate [open]"]
```
