# Bead: sase-1yi — test\_jk\_navigation\_does\_not\_stat\_or\_parse\_config fails when a leftover Footprint flush thread reads its generation file

[Bead Pages](../README.md) / sase-1yi

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1mo--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1mo.md) · **Size:** small
**Created:** 2026-12-14 17:28:15 EST

## Description

`test_jk_navigation_does_not_stat_or_parse_config` fails when the process-wide Footprint flush thread, left running by an earlier test in the same xdist worker, does its idle 60-second read of `.sase/footprint/generation` inside the test's any-thread no-disk guard. The snippets panel itself reads nothing. Keep the guard strict for the code under test; stop or exclude the unrelated flush thread.

---

\## Flake report

- **Test:** `tests/ace/tui/modals/test_snippets_panel.py::test_jk_navigation_does_not_stat_or_parse_config`
- **Repro:** `sase tool run check`

Failed once in the scoped lane of `sase tool run check` a6c85074741292679b6cc6677932a5c5 (2 failed, 65958 passed, parallel xdist). Passed 5 of 5 when rerun alone on the same tree.

    snippet j/k must not touch disk:
      pathlib.Path.read_text(.../.sase/footprint/generation) from sase/footprint/_tui.py:194 in _read_generation

Root cause: the Footprint flush thread is process-wide (`sase.footprint._tui._THREAD`). An earlier test in the same xdist worker starts it, and every `FLUSH_INTERVAL_S` (60 s) an idle pass of `_flusher_loop` reads the generation file. This test calls `forbid_sync_file_io(..., any_thread=True)`, so a read that lands inside the guarded block fails it, although j/k did nothing.

Reproduced on clean HEAD e563d84c4a: start `_flusher_loop` in a daemon thread from an autouse fixture with `FLUSH_INTERVAL_S = 0.01`, then run the node. It fails with the same message.

Possible fixes: stop the flusher between tests (`_reset_for_tests` already does this, but only the footprint tests call it), or have the guard ignore the named flush thread. This is the only test file that uses `any_thread=True`.

## Lineage

```mermaid
flowchart TD
    n0["sase-1yi: test_jk_navigation_does_not_stat_or_parse_config fails when a leftover Footprint flush thread reads its generation file [ready]"]
```
