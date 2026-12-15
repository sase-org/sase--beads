# Bead: sase-1ds — Agent dismiss does a synchronous notification-store write and full-store read on the UI thread

[Bead Pages](../README.md) / sase-1ds

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1d7.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1d7.land.md) · **Size:** medium
**Created:** 2026-09-30 19:55:17 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1d7][1] | Epic whose ack pipeline (_unread_ack_writer, ack_agent_completions) this dismiss path should reuse |
| related | [bead:sase-1u6][2] | Adjacent UI-thread notification-store I/O on the dismiss path; the startup snapshot read in caller (d) may share its fix |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1d7/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1u6/README.md

<!-- sase:links:end -->

## Description

Discovered by the sase-1d7 land agent (sase-1d7.land) on 2026-09-30 at master 788a9311f8 during epic verification; the sase-1d7.12 phase plan (core_unread_ack_index.md) explicitly deferred moving these callers.

---

\## Bug

- **Location:** `src/sase/ace/tui/actions/agents/_unread_state.py:_dismiss_agent_completion_notifications_for_dismissed_agents`

Dismissing agents from the Agents tab (`x` single dismiss in `_dismissing.py:~375`, bulk dismiss in `_dismissing.py:~223`, and save-and-dismiss in `_marking.py:~150`) calls `_dismiss_agent_completion_notifications_for_dismissed_agents` (`src/sase/ace/tui/actions/agents/_unread_state.py:382`) on the UI thread. That method:

1. calls `sase.notifications.dismiss_agent_completion_notifications_matching_agents(...)` synchronously, a Rust read-modify-write of the whole notification store under its lock; then
2. calls `self._refresh_notification_count()` (`_notification_polling.py:344`), which does a synchronous full-store read via `_read_notification_snapshot_from_provider()` on the UI thread.

Read the code path, or set `SASE_TUI_PERF`/`tui_trace` and dismiss an agent on a store of a few thousand rows: the dismiss key blocks the main loop for the Rust write plus a full snapshot parse.

Root cause: epic sase-1d7 moved only the read-side ack paths (`,u`, `,j`, row select) onto the coalescing ack writer (`_unread_ack_writer.py`, one `ack_agent_completions` Rust call per batch, cache removal by returned ids, async guarded resync). Its core-unread-ack-index phase plan explicitly left the dismiss callers on the old synchronous path ("Do not move those callers in this tale"). Fix: route explicit dismissal through the same worker (or `ack_agent_completions` off-thread), remove returned ids from the cached snapshot, and replace `_refresh_notification_count()` with the guarded `_refresh_notification_count_async`, following the sase-1d7 ack-pipeline design and tests (`tests/ace/tui/test_unread_ack_pipeline.py` has a main-thread-read guard to copy).


Every agent dismiss on the default Agents tab does UI-thread notification-store I/O that scales with the store (about 5 MB / 1.5k rows after the sase-1d7 diet, previously 19 MB). That is a visible hitch per dismiss and violates the tui_perf placement rule that the sase-1d7 epic applied to acks.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ds: Agent dismiss does a synchronous notification-store write and full-store read on the UI thread [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.grk][1] | Need CI-green phase closeout plus remaining high-impact candidates and install-canary drafts to judge conflict and priority | 1 |
| read-by | [agent:sase-1tz.2.1.land][2] | Item 4: check whether this open UI-thread notification-store I/O task overlaps the remaining main-thread FS callers | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md

<!-- sase:referenced-by:end -->
