# Bead: sase-1k6 — test\_commit\_view\_modal\_toggles\_plan\_and\_restores\_cached\_diff times out waiting for the cached diff under a loaded check lane, passes in isolation

[Bead Pages](../README.md) / sase-1k6

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jy.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md) · **Size:** large
**Created:** 2026-10-11 19:13:19 EDT · **Closed:** 2026-11-27 10:10:20 EST

## Description

\## Flake report

- **Test:** `tests/ace/tui/modals/test_commit_view_modal.py::test_commit_view_modal_toggles_plan_and_restores_cached_diff`
- **Repro:** `sase tool run check (scoped lane under host load)`

Proposed by sase-1jy.2 (note #3, epic sase-1jy). Check ToolRun 583fbaceaa0036d7e5a4e4a04a4eda2a (2026-10-11, host load 18-40) failed with 'AssertionError: wait_for(_wait_for_diff.<locals>.<lambda>) timed out after 5.0s' / 'commit diff did not load expected text: +new' (triaged NEW). It passed in isolation on the clean base, and tests/ace/tui/modals/test_commit_view_modal.py passed in full on master d289b664a6 in the land agent's rerun. Fail rate: 1 loaded-lane failure, 0 serial failures. Likely a fixed 5 s wait under heavy load; unconfirmed. Closed sase-13u (tmp-path truncation) is a different cause.

## Notes

[2026-11-27T15:10:20Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: The bead's diagnosis was a fixed 5s wait ('wait_for(_wait_for_diff...) timed out after 5.0s'); _wait_for_diff uses sase.ace.testing.wait_for with the default timeout, which 4a7ce0f330 (2026-11-07) raised to the 60s DEFAULT_WAIT_TIMEOUT hang detector. No failure records of the node in the 30-day store; no +1s.

## Lineage

```mermaid
flowchart TD
    n0["sase-1k6: test_commit_view_modal_toggles_plan_and_restores_cached_diff times out waiting for the cached diff under a loaded check lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jy.land][1] | Confirm status and links after filing follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md

<!-- sase:referenced-by:end -->
