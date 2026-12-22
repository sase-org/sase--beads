# Bead: sase-22v — sase-core: clippy fails on Rust 1.95 at lookup\_recovery.rs:310 and on a test assertion that can never fail

[Bead Pages](../README.md) / sase-22v

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-229.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.land/README.md) · **Size:** small
**Created:** 2026-12-22 00:55:12 EST

## Description

Proposed by sase-229.1 (note #1). The epic did not cause this: the phase reproduced it on unmodified HEAD 8281196d, and both lines are unchanged at 60b9df0f.

`just check` in sase-core fails clippy on apollo, whose `stable` toolchain is still Rust 1.95.0. The latest stable is 1.100.1. GitHub CI installs the latest stable and passes, so only agents on apollo are blocked.

- `crates/sase_core/src/agent_scan/index/lookup_recovery.rs:310`: `clippy::nonminimal_bool` on `!kind.is_dir() && !(kind.is_symlink() && entry.path().is_dir())`.
- `crates/sase_core/src/editor/sase_block/analyze_tests.rs:495`: `clippy::overly_complex_bool_expr` on `assert!(!worker.prompt_omitted || true)`. This assertion can never fail, so it tests nothing on any toolchain.

Fix: simplify the first expression, and make the second assert the intended `prompt_omitted` value. Updating apollo's Rust toolchain would hide the lint but leave the empty assertion.

---

\## CI failure

- **Node:** `clippy: crates/sase_core/src/agent_scan/index/lookup_recovery.rs:310`

Clippy is deterministic; the phase reproduced it on unmodified HEAD 8281196d with Rust 1.95.0.

## Lineage

```mermaid
flowchart TD
    n0["sase-22v: sase-core: clippy fails on Rust 1.95 at lookup_recovery.rs:310 and on a test assertion that can never fail [open]"]
```
