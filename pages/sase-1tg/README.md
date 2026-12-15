# Bead: sase-1tg — Gateway byte-range media route for streaming and seeking video artifacts

[Bead Pages](../README.md) / sase-1tg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1tb.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tb.land.md) · **Size:** large
**Created:** 2026-11-17 19:46:55 EST

## Description

\## Feature proposal

Add an HTTP byte-range media route (Range requests answered with 206 Partial Content) for artifact files to the SASE gateway. Web, mobile, and remote frontends could then stream and seek video artifacts without downloading the whole file first. Shared backend behavior belongs in sase-core under the Rust core backend boundary, so this likely needs a sase-core route plus binding and pin updates.

Proposed by phase bead sase-1tb.6 (motion-handoff) note #4 and routed here by the sase-1tb land agent. Background: research:202611/fast_video_artifact_pane/fast_video_artifact_pane.md.


Epic sase-1tb stayed in the Python TUI (requirement R9) and listed "No sase-core or gateway work" as a non-goal. The gateway route was deferred by name in its plan's "Deferred" list.

## Lineage

```mermaid
flowchart TD
    n0["sase-1tg: Gateway byte-range media route for streaming and seeking video artifacts [ready]"]
```
