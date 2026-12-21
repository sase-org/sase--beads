# Bead: sase-22b — Expose the agent-scan marker file set from sase\_core\_rs and drop the Python allowlist copy

[Bead Pages](../README.md) / sase-22b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21z.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.land/README.md) · **Size:** small
**Created:** 2026-12-21 16:24:50 EST

## Description

\## Feature proposal

Expose the agent-scan marker file set from sase-core through `sase_core_rs` (for example a
`agent_scan_marker_files()` binding that returns the union of `MARKER_FILES` in
`crates/sase_core/src/agent_scan/index/record_summary.rs` and the finalizer files in
`host_completion.rs`). Then have sase's watcher allowlist `_AGENTS_RELEVANT_ARTIFACT_MARKERS`
(`src/sase/ace/tui/actions/event_refresh/_constants.py`, also read by
`_manual_refresh_witness.py` and `_artifact_paths.py`) derive from that binding, and replace
the hand-pinned list in the watcher-integrity parity test with a check against the binding.
Move `sase-core-revision.txt` past the sase-core commit as `docs/contribute/rust-backend.md`
describes, and add the binding to that doc's binding list.

Today the same set lives in three places, and they can drift silently: a new marker the Rust
scanner reads but the watcher ignores becomes a row only the 300 s sanity floor or `rr`
fixes. Proposed by sase-21z.4 (watcher-integrity) note #1. `getattr(sase_core_rs,
"agent_scan_marker_files")` is absent, so that phase pinned the list in a test as its plan
directed.


Epic sase-21z's watcher-integrity phase was told to pin the list in a test and record a
follow-up when the binding did not exist yet. Adding a new sase-core binding plus a pin move
is a separate cross-repo change (rust_core_backend_boundary), not part of making the
Agents tab converge.

## Lineage

```mermaid
flowchart TD
    n0["sase-22b: Expose the agent-scan marker file set from sase_core_rs and drop the Python allowlist copy [open]"]
```
