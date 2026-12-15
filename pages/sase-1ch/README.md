# Bead: sase-1ch — Crash-safe per-session prompt-draft journal recovered into Stash on next TUI start

[Bead Pages](../README.md) / sase-1ch

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ca.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ca.land.md) · **Size:** large
**Created:** 2026-09-28 19:19:31 EDT

## Description

\## Feature proposal

A crash-safe, per-session prompt-draft journal for the ACE TUI. While a prompt bar holds a non-empty draft, periodically autosave it (debounced on edits plus a timer) to a per-session journal file under SASE_HOME. Remove the entry when the draft is submitted, stashed, or explicitly discarded. On the next TUI start, import any leftover journal entries into Stash with `source="recovered"` (through the guarded `prompt_stash_facade`) and toast how many were recovered.

This covers the exits that epic sase-1ca could not: SIGKILL, OOM kill, terminal/tmux window close, and host crash with a draft open. sase-1ca deliberately does not stash from signal handlers.


The approved sase-1ca plan ("Never lose stashed prompts") listed this under "Out of scope and follow-up candidates". That epic fixed the stash, restore, capture, and explicit quit paths and added the append-only stash archive. A journal is a new persistence mechanism with its own lifecycle, import semantics, and junk-row risk for agent- or screenshot-driven TUIs, so it needs its own design.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ch: Crash-safe per-session prompt-draft journal recovered into Stash on next TUI start [ready]"]
```
