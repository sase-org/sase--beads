# Bead: sase-1fg — tui\_trace.jsonl grows without bound while SASE\_TUI\_TRACE is enabled

[Bead Pages](../README.md) / sase-1fg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1es.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1es.land/README.md) · **Size:** small
**Created:** 2026-10-02 23:47:58 EDT · **Closed:** 2026-11-17 11:04:36 EST

## Description

\## Bug

- **Location:** `src/sase/ace/tui/util/trace.py _write_line`

Proposed by sase-1es.8 (note #6), named in plan:202610/pager_performance.md, and confirmed on master 702c8c3167. `src/sase/ace/tui/util/trace.py` `_write_line` (about line 121) appends every span to `~/.sase/perf/tui_trace.jsonl` (or SASE_TUI_TRACE_PATH) with `open(path, "a")`. It has no size cap, rotation, or pruning. Tracing is opt-in (SASE_TUI_TRACE=1), but a user who leaves it on, or a long-lived TUI with many spans per keystroke, grows the file without bound. Repro: `SASE_TUI_TRACE=1 sase tui`, use it, and watch `ls -l ~/.sase/perf/tui_trace.jsonl` grow with no bound. Fix: add a size-capped rotation (for example, roll to `.1` past N MB) in the background writer, with a test.


Unbounded disk growth under ~/.sase/perf while tracing is enabled. It is low severity because tracing is opt-in, but sase guardrails forbid unbounded logs.

## Notes

[2026-11-17T16:04:36Z · 1dg] Backlog triage: fixed by c580b689c1 (2026-11-16), which rotates tui_trace.jsonl by size through append_jsonl_record(max_bytes=SASE_TUI_TRACE_MAX_BYTES).

## Lineage

```mermaid
flowchart TD
    n0["sase-1fg: tui_trace.jsonl grows without bound while SASE_TUI_TRACE is enabled [closed]"]
```
