# Bead: sase-1tf — Persistent artifact viewer pane or mpv IPC instead of spawn-per-open

[Bead Pages](../README.md) / sase-1tf

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1tb.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tb.land.md) · **Size:** large
**Created:** 2026-11-17 19:46:49 EST

## Description

\## Feature proposal

Today every artifact open spawns a new tmux split and a new Python viewer child, and every `space` press spawns a fresh mpv. Keep a long-lived artifact viewer pane/process instead, or drive mpv through its JSON IPC socket. Later opens, next/previous navigation, and motion starts would then reuse a warm process: no split, interpreter start, or mpv startup per action, and seek/play could resume without a restart. The current launch path lives in src/sase/ace/tui/graphics/_viewer_tmux.py and _viewer_launch.py, with the async split in src/sase/ace/tui/actions/agents/_panel_artifact_open.py. The motion path is _viewer_loop_video.py `_play_motion` / artifact_video_motion_command.

Proposed by phase bead sase-1tb.6 (motion-handoff) note #3 and routed here by the sase-1tb land agent. Background: research:202611/fast_video_artifact_pane/fast_video_artifact_pane.md.


Epic sase-1tb's non-goals exclude persistent-pane and mpv-IPC work ("No persistent-pane or mpv-IPC work"). The plan deferred it so the epic could first remove the per-open launch tax inside the existing spawn-per-open model.

## Lineage

```mermaid
flowchart TD
    n0["sase-1tf: Persistent artifact viewer pane or mpv IPC instead of spawn-per-open [ready]"]
```
