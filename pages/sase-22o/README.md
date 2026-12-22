# Bead: sase-22o — just check fails at lint (test waits): test\_artifact\_cli\_resolve.py:684 pragma wrapped off its sleep line

[Bead Pages](../README.md) / sase-22o

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-22n--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-22n.md) · **Size:** small
**Created:** 2026-12-21 21:27:45 EST

## Description

`just check` fails at `lint (test waits)` on clean master:

    tests/main/test_artifact_cli_resolve.py:684: fixed-sleep-missing-pragma

Root cause: commit 2be1226ae2 added `time.sleep(0.2)` with its
`# sase-test-wait:` pragma too long for one line. The Python formatter wrapped the
call, so the pragma now sits on the closing-parenthesis line (686) and
`tools/check_test_wait_helpers` no longer sees it on the line of the sleep (684).

Fix: shorten the pragma reason so `time.sleep(0.2)  # sase-test-wait: ...` stays on
one line after `just fmt-py`, or replace the sleep with an observable wait. Then run
`just _lint-test-waits`.

Found while implementing sase-22n, whose diff does not touch this file. ToolRun
2d7c8c3b5cd9f28ef9c133fa795e0fe0 stopped here. A keep-going rerun passed every other
stage, including the full test suite.

---

\## CI failure

- **Node:** `tests/main/test_artifact_cli_resolve.py:684 (just _lint-test-waits)`

The lint is a static scan and fails on every run of the unchanged file at HEAD and origin/master.

## Lineage

```mermaid
flowchart TD
    n0["sase-22o: just check fails at lint (test waits): test_artifact_cli_resolve.py:684 pragma wrapped off its sleep line [open]"]
```
