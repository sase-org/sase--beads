# Bead: sase-225 — sase update on Apollo over non-login SSH fails rust\_dev\_install because just is not on PATH

[Bead Pages](../README.md) / sase-225

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21s.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21s.land/README.md) · **Size:** small
**Created:** 2026-12-21 15:02:19 EST

## Description

\## Bug

- **Location:** `src/sase/dev_update/_plan_reconcile.py rust_dev_install step (bare just) / Apollo non-login SSH PATH`

Proposed by sase-21s.7 note #4 (Apollo machine-floor phase of epic sase-21s, 2026-12-21).

Run `sase update -j` on Apollo over a non-login SSH session (`ssh apollo 'sase update -j'`).
The dev-update reconcile step `rust_dev_install` (src/sase/dev_update/_plan_reconcile.py,
`command=("just", "rust-dev-install-uv-tool")`) fails with `[Errno 2] ... just`, because the
restricted non-login SSH PATH does not include `~/.cargo/bin`, where `just` is installed.
In the observed run, git still fast-forwarded sase 7291e039c -> 5aeb092e6 and sase-bob
525aa9436 -> 279ccfa. The restart was skipped_no_change and rust_prebuild reported
stamp-missing. The existing sase-core-rs 0.46.13 install happened to stay importable.
sase-21s.8 avoided the failure only by putting `~/.cargo/bin` on PATH in its wrapper by hand.

Root cause: the reconcile step runs bare `just` and relies on the caller's PATH. Fix it in
one of two ways. (a) Resolve `just` the way the update path already resolves cargo
(`shutil.which` with a `~/.cargo/bin` fallback, or a preflight that fails fast and names the
missing tool before git fast-forwards). (b) Make Apollo's non-login shell environment
(chezmoi-managed zshenv/profile) export `~/.cargo/bin`. Option (a) protects every host.


An agent-driven `sase update` on Apollo (the normal channel for rolling out SASE changes there,
e.g. sase-21s.7/.8) leaves a half-applied update. Git checkouts move forward, but the Rust dev
artifacts are not rebuilt. A later binding change would then leave Apollo running Python
code against a stale sase_core_rs.

## Lineage

```mermaid
flowchart TD
    n0["sase-225: sase update on Apollo over non-login SSH fails rust_dev_install because just is not on PATH [open]"]
```
