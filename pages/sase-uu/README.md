# Bead: sase-uu — Fix ACE memory-review notification nested Textual app crash

[Bead Pages](../README.md) / sase-uu

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ew](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0ew/README.md) · **Size:** medium
**Created:** 2026-08-27 11:53:43 EDT · **Closed:** 2026-09-18 12:14:03 EDT

## Description

While implementing plan:202608/pager_screen.md, the same nested Textual app failure class was found in the memory-review notification action. `handle_memory_review` suspends ACE and calls `MemoryReviewTuiApp(...).run()` from the running ACE app. That still enters Textual synchronous App.run behavior inside an already-running event loop. This is out of scope for the pager-screen change but should be fixed by hosting the review UI as a screen or otherwise avoiding nested App.run from ACE.

---

\## Bug

- **Location:** `src/sase/ace/tui/actions/agents/_notification_handlers.py:134 handle_memory_review`

Open an ACE notification whose action is `memory_review` while the ACE TUI is already running. `handle_memory_review` enters `app.suspend()` and calls `MemoryReviewTuiApp(initial_proposal_id=...).run()`, which drives Textual through its synchronous `App.run` path from inside ACE active event loop. Existing coverage in `tests/ace/tui/test_memory_review_notification_action.py` stubs the review app `run()` method, so it does not execute the failing nested Textual path.

Opening a memory-review notification can crash or tear down the ACE control surface instead of returning to the Agents/Patches tabs. It is the same nested Textual App failure class as the pager `v` keypath that plan:202608/pager_screen.md fixed.

## References

- file:explicit:834d99bb623f316295fc66ea

## Lineage

```mermaid
flowchart TD
    n0["sase-uu: Fix ACE memory-review notification nested Textual app crash [closed]"]
```
