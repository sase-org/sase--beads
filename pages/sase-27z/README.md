# Bead: sase-27z — test\_batch\_notifies\_at\_reserve\_once\_per\_provider\_and\_reset loses a reading when the usage store lock times out

[Bead Pages](../README.md) / sase-27z

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.fleet-4p--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.fleet-4p.md) · **Size:** large
**Created:** 2026-12-29 17:02:40 EST

## Description

\## Flake report

- **Test:** `tests/llm_provider/test_usage_pacing_alerts.py::test_batch_notifies_at_reserve_once_per_provider_and_reset`
- **Repro:** ``

Failed once in a full test-scoped run (1 failed, 7991 passed) while lint and docs stages ran beside it. Then passed 3 of 3 times as a file (three runs at once), and passed in the next full run (7992 passed) after a rebase onto 130b6f727a. So 1 failure in 5 runs, not reproduced serially.

The captured log shows the cause: record_provider_usage_observation raised "TimeoutError: timed out waiting for the provider-usage store lock ... waited_ms=250" for codex and agy. The holder was the test process itself (another refresh worker thread in the same batch). refresh_runner.py logs a warning and drops the reading, so no reserve notice is sent for codex and the assertion sees {'claude'} instead of {'claude', 'codex'}.

A fix must decide whether the 250 ms limit is only too tight for the test, or whether a real refresh on a busy machine also loses readings this way.

## Lineage

```mermaid
flowchart TD
    n0["sase-27z: test_batch_notifies_at_reserve_once_per_provider_and_reset loses a reading when the usage store lock times out [open]"]
```
