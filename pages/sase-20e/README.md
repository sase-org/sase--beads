# Bead: sase-20e — test\_a\_supervisor\_killed\_while\_its\_followup\_starts\_is\_settled flakes under loaded diff-scoped just check

[Bead Pages](../README.md) / sase-20e

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-209.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-209.land/README.md) · **Size:** large
**Created:** 2026-12-18 17:59:38 EST

## Description

\## Flake report

- **Test:** `tests/monitor/test_monitor_settlement_recovery.py::test_a_supervisor_killed_while_its_followup_starts_is_settled`
- **Repro:** `sase tool run check`

Proposed by sase-209.2 (epic sase-209): failed once as NEW in the diff-scoped pytest lane of check run 88b808a7296c3b36a5a2a3c7b8db4834 (athena host load1 45-86), then passed 47/47 across an isolated rerun and the full 46-test file scope on the unchanged tree. Phase sase-209.2 did not touch monitor settlement recovery.

## Lineage

```mermaid
flowchart TD
    n0["sase-20e: test_a_supervisor_killed_while_its_followup_starts_is_settled flakes under loaded diff-scoped just check [open]"]
```
