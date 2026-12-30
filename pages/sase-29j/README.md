# Bead: sase-29j — TUI import footprint guard is red on master: 11,368,244 bytes against the 11,366,949 cap since 8d5b4c355c

[Bead Pages](../README.md) / sase-29j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-eg.test\_memory\_agents\_view.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-eg.test_memory_agents_view.0/README.md) · **Size:** medium
**Created:** 2026-12-30 16:57:33 EST

## Description

`tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget` fails on master b71b8f12ca: the TUI app import loads 11,368,244 normalized source bytes against the 11,366,949 cap (1,295 over, 2675 sase.* modules).

Found by ToolRun 5a52d29b7e48a307d2a622ac82787da7 during a tests-only split of `tests/memory/test_memory_agents_view.py` with an empty `src/` diff.

Attribution, from `tools/tui_import_closure --diff <sha>` per commit:

- 47308c84a9: 11,366,706 (passes, 243 bytes left)
- 8d5b4c355c: 11,367,872 (+1,166, first commit over the cap)
- b71b8f12ca: 11,368,244 (+372)

No sase.* module was added in b71b8f12ca; its growth is edits in modules already imported (`_queue_weight_badge` +471, `_clan_queue_budget` +387, `_loading_filter` +285, `_agent_display_hint_cache` +225, offset by reductions elsewhere).

Follow the ratchet policy comment in the test: defer first-paint code first, and raise the cap only for named bytes that cannot be deferred.

---

\## CI failure

- **Node:** `tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget`

Four runs on the same tree, one in the full lane and three alone, measured the same 11,368,244 bytes. The measurement is a deterministic source-byte count, not a timing.

## Lineage

```mermaid
flowchart TD
    n0["sase-29j: TUI import footprint guard is red on master: 11,368,244 bytes against the 11,366,949 cap since 8d5b4c355c [open]"]
```
