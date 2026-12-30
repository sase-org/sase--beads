# Bead: sase-29g — Stop SASE agents from compiling bob\_cli and other huge crates on the MacBook

[Bead Pages](../README.md) / sase-29g

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29c](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29c/README.md) · **Size:** medium
**Created:** 2026-12-30 12:45:59 EST

## Description

SASE agents can start a compile of `bob_cli` on the MacBook (hypnos, 8 GB of memory). It does not fit, so it swaps, slows the whole Mac and may never finish.

**Root cause.** `home/dot_cargo/config.toml.tmpl` in chezmoi gives athena and apollo a `rustc-wrapper` that queues the largest crates until memory is free. The hypnos branch sets only `[profile.dev]` options, so nothing checks memory there.

**Evidence.**
- dev-4b, 2026-12-30: two foreground `cargo build --locked --bin bob` runs on hypnos were cut off after 30 and 20 minutes. They took 51 of the run's 55 minutes. athena needs 3m16s.
- macOS diagnostic reports from 2026-12-28 show rustc peaking at 8,967 MB during a `bob` build on the same Mac.
- fleet-4g (2026-12-28) traced high Mac load to the same compile, started over SSH from athena, and advised keeping `bob` builds off the Mac. No guard followed.

**Suggested shape.** Add a small hypnos wrapper through the same template. When a SASE agent starts a compile of `bob_cli`, `sase_core`, `sase_core_rs` or `sase_gateway`, exit at once with a message that says to build on athena or use the installed binary. Provide an explicit override.

**Watch for.**
- `sase update` and the background Rust prebuild compile `sase_core` on the Mac on purpose. They must keep working, as must Bryan's own installs.
- Builds that arrive over SSH from athena or apollo do not carry the `SASE_AGENT` variables, so an environment check alone misses them.

---

\## Feature proposal

A rustc wrapper for hypnos, set in chezmoi's Cargo config template, that refuses agent compiles of bob_cli, sase_core, sase_core_rs and sase_gateway and says to build on athena.

sase-29c only asks why dev-4b was slow. The guard changes the Mac's build setup in chezmoi and has to keep sase update and Bryan's own installs working.

## Lineage

```mermaid
flowchart TD
    n0["sase-29g: Stop SASE agents from compiling bob_cli and other huge crates on the MacBook [open]"]
```
