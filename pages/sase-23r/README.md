# Bead: sase-23r — test\_monitor\_sleep\_one\_next fails when run alone: patched Popen breaks termination.py's eager annotations

[Bead Pages](../README.md) / sase-23r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-23p--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-23p.md) · **Size:** xsmall
**Created:** 2026-12-22 23:43:36 EST

## Description

`tests/fakey/test_pipe_e2e.py::test_monitor_sleep_one_next_still_attaches_and_transfers_claim`
fails when it runs before anything has imported `sase.supervision.termination`.

Root cause: the test replaces `subprocess.Popen` with a plain function and then calls
`start_monitor`. That reaches the first import of `src/sase/supervision/termination.py`
(through `sase.tool.handoff`, `sase.tool.demand`, and `sase.tool.executor_process`). The
module has no `from __future__ import annotations`, so its signatures evaluate
`subprocess.Popen[bytes]` at import time and raise
`TypeError: 'function' object is not subscriptable`, which surfaces as a `MonitorError`.

Likely fix: add `from __future__ import annotations` to
`src/sase/supervision/termination.py`, then check the sibling modules in that package for
the same eager annotation. `tools/check_eager_annotations` does not catch this because
the annotation is valid while `Popen` is unpatched.

---

\## CI failure

- **Node:** `tests/fakey/test_pipe_e2e.py::test_monitor_sleep_one_next_still_attaches_and_transfers_claim`

It fails every time the test runs alone or first on a worker, including on an unmodified export of e1ba0e8461 (`pytest tests/fakey/test_pipe_e2e.py -k monitor_sleep`), and four times in the sase-23p workspace with and without xdist. It passes when the module is imported first (`pytest -p sase.supervision.termination ... -k monitor_sleep`), so the result depends only on import order.

## Lineage

```mermaid
flowchart TD
    n0["sase-23r: test_monitor_sleep_one_next fails when run alone: patched Popen breaks termination.py's eager annotations [open]"]
```
