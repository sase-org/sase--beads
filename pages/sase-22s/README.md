# Bead: sase-22s — Background Rust prebuild cannot find cargo or rustc outside the caller's PATH

[Bead Pages](../README.md) / sase-22s

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-22l.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.land/README.md) · **Size:** small
**Created:** 2026-12-21 22:01:47 EST

## Description

Proposed by sase-22l.4 note 1; confirmed by the sase-22l land agent on master 09ca987b92.

The background Rust prebuild looks up its tools on the caller's PATH only. `prebuild_cache.current_provenance` runs a bare `rustc --version`, and `prebuild_producer._build_set` runs a bare `cargo build` (maturin also needs cargo). f8bfe724cd added `sase.dev_update.rust_tools`, which finds these tools in ~/.cargo/bin too, and used it for the rebuild and prebuild-consume steps, but not for the producer. The TUI schedules the producer through `schedule_rust_prebuild`.

Fix: run the producer's commands with the PATH from `resolve_rust_rebuild_tools()`.

---

\## Bug

- **Location:** `src/sase/dev_update/prebuild_producer.py (_build_set); src/sase/dev_update/prebuild_cache.py (current_provenance)`

Call `current_provenance` for a sase-core checkout with the runner from `sase.dev_update.prebuild`. With ~/.cargo/bin on PATH it returns provenance. With PATH=/usr/bin:/bin it returns None even though ~/.cargo/bin/rustc exists, so the producer cannot build.


The prebuild is skipped, so the next sase update does a full Rust rebuild. Nothing breaks.

## Lineage

```mermaid
flowchart TD
    n0["sase-22s: Background Rust prebuild cannot find cargo or rustc outside the caller's PATH [open]"]
```
