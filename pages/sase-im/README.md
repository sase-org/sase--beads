# Bead: sase-im — Revisit true single-cargo-build packaging for the dev-update Rust install

[Bead Pages](../README.md) / sase-im

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-i9.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-i9.land/README.md) · **Size:** medium
**Created:** 2026-08-09 17:23:06 EDT · **Closed:** 2026-08-10 09:08:52 EDT

## Description

Proposed by phase bead sase-i9.2 (epic sase-i9, 'Build the Rust core and LSP in one feature-unified cargo invocation') as a PROPOSED FOLLOW-UP. That phase's plan A was to collapse the two dev-update Rust builds into one cargo invocation whose feature-unified dependency graph both artifacts share, so sase_core compiles once per update instead of twice.

Measured evidence recorded on sase-i9.2: a feature-unified 'cargo build --profile <p> -p sase_core_py -p sase_xprompt_lsp --features sase_core_py/extension-module' took 188.15s, and the following 'maturin develop' still rebuilt for 99.20s instead of only packaging. maturin 1.14 reruns 'cargo rustc' after the shared build, so the shared cache did not carry over.

The phase therefore shipped the plan-B fallback documented in plans:202608/fast_dev_update.md: per-artifact CARGO_TARGET_DIR isolation ('<sase-core>/target/uv-tool-py' and 'target/uv-tool-lsp', Justfile recipes rust-dev-install / rust-dev-install-uv-tool). That stops the two builds from invalidating each other's cached units but still compiles sase_core twice on a core change, and costs a second target directory of disk.

Scope: find out whether a newer maturin, 'maturin build --skip-auditwheel'/'--frozen', a hand-packaged wheel built from the shared target dir, or a maturin flag can make the packaging step reuse the feature-unified build's artifacts, and if so replace the target-dir isolation. Re-measure cold and warm 'just rust-dev-install-uv-tool' against the numbers above and against docs/rust_backend.md before switching. Lower priority now that the sase-i9.4 prebuild cache usually removes the compile from the interactive path entirely; this only helps runs that miss the cache.

## Lineage

```mermaid
flowchart TD
    n0["sase-im: Revisit true single-cargo-build packaging for the dev-update Rust install [closed]"]
```
