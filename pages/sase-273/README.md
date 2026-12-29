# Bead: sase-273 — test\_kill\_process\_group\_permission\_error reads the real /proc for PID 12345 and can report signalled

[Bead Pages](../README.md) / sase-273

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-264.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-264.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 04:24:12 EST

## Description

\## Flake report

- **Test:** `tests/test_agent_kill.py::test_kill_process_group_permission_error`
- **Repro:** `.venv/bin/python -m pytest tests/test_agent_kill.py -k permission_error`

In the 0.20.0 rehearsal https://github.com/sase-org/sase/actions/runs/52347693849/job/161914368959 (Python 3.14.11, commit 777a4833fd, worker gw1) the test got `signalled` instead of `failed`. It failed once in four rehearsals, and passes alone on that commit and on master c07ab403f0.

Likely cause, shown by a controlled probe in sase-264.1.2 note 21: the test calls `_kill_process_group(12345)` with a fixed PID and mocks only `os.killpg`. `pid_is_thread` in src/sase/core/process_identity.py still reads the real /proc. If 12345 happens to be a live thread ID on the machine, the identity guard rejects the target before the mock is called, and the TUI reports `signalled`. The PID state of that runner was not recorded, so this is not proven for the CI failure.

Fix the test, not the guard: give it a fake /proc root or mock the identity check. Other tests in tests/test_agent_kill.py use 12345 too.

## Lineage

```mermaid
flowchart TD
    n0["sase-273: test_kill_process_group_permission_error reads the real /proc for PID 12345 and can report signalled [open]"]
```
