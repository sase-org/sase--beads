# Bead: sase-2as — test\_sigterm\_handler\_subprocess\_survives\_signal\_burst exits -15 when a slow burst reaches the child during shutdown

[Bead Pages](../README.md) / sase-2as

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-en.test\_approve\_options\_modal\_state.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-en.test_approve_options_modal_state.0/README.md) · **Size:** small
**Created:** 2027-01-01 08:32:44 EST

## Description

The test sends 21 SIGTERMs to a child and expects exit code 0. The child's handler is soft, so the child prints `clean-exit` and exits after the first signal. If a busy host slows the parent's burst, later signals arrive while the child's Python is already shutting down, and the child dies with -15.

Measured with the same child program, 30 runs each:

- 1 signal, or 21 signals with no gap: exit 0 in 30 of 30.
- 21 signals with a 1 ms or 5 ms gap: exit -15 in 30 of 30, always after `clean-exit` was printed.

So the soft handler works during the loop. What is not covered is a SIGTERM that lands during interpreter shutdown.

Suggested fix: make the child stay alive until the parent has sent the whole burst (for example, wait for a line on stdin before exiting). Real runners may also see a repeated SIGTERM during shutdown; decide whether that matters before changing `runner_signals.py`.

---

\## Flake report

- **Test:** `tests/test_axe_runner_utils_signals.py::test_sigterm_handler_subprocess_survives_signal_burst`
- **Repro:** ``

Failed once in the parallel lane of ToolRun a6ac21df4e96a1dc1245c570e56addf5 with `assert -15 == 0`, on a change that only split another test file. Passed 3 of 3 serial reruns on the same tree. Stretching the burst with a 1 ms gap reproduces the -15 exit in 30 of 30 runs of the same child program.

## Lineage

```mermaid
flowchart TD
    n0["sase-2as: test_sigterm_handler_subprocess_survives_signal_burst exits -15 when a slow burst reaches the child during shutdown [open]"]
```
