# Bead: sase-1gr — Converge apollo and the Mac onto the macro rename: chezmoi update, ~/sase/macros, sase-macro-lsp, and a macros-capable sase

[Bead Pages](../README.md) / sase-1gr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1eq.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eq.land.md) · **Size:** small
**Created:** 2026-10-05 10:11:37 EDT

## Description

\## Feature proposal

Converge apollo and the Mac (kellys-macbook-pro) onto the macro rename's chezmoi and sase state, as was done on athena:

1. On each machine, run `chezmoi update -a --force`, so the live chezmoi source contains chezmoi 643112de ("migrate home sase xprompts sources to macros") and 50ff3b07 ("install sase-macro-lsp, drop stale xprompt binary").
2. Confirm `~/sase/macros/` exists with pick_plan.md and sshot.yml, `~/sase/xprompts/` is gone, and `~/.config/sase/sase.yml` uses the `macros:` key.
3. Confirm `sase-macro-lsp` is on PATH and `sase doctor` reports tools.macro_lsp OK.
4. On the Mac, first confirm a macros-capable sase is installed (sase-1eq.11 found no sase on PATH there). Otherwise the applied `macros:` key and `~/sase/macros/` will not be read.
5. Run `sase skill init --check` and `sase update` if they show drift.

Evidence: sase-1eq.11 PROPOSED FOLLOW-UPs #4 and #5. On 2026-10-05 the sase-1eq land agent verified athena is already converged: the live sase is at 17c2907d3, `~/sase/macros` holds pick_plan.md and sshot.yml, `~/sase/xprompts` is absent, sase.yml has `macros:`, sase-macro-lsp is at ~/.cargo/bin, and `chezmoi status` shows no macro or xprompt drift. Apollo and the Mac were not checked from athena.


Epic sase-1eq's audit-deploy phase scoped live migration to athena, which is done. Apollo and the Mac converge through their own chezmoi and sase updates, and the Mac is often offline. That is per-machine operational follow-through that cannot run from an athena agent turn, the same shape as sase-1gc.

## Notes

[2026-10-05T14:15:23Z · sase-1eq.land] RELATED (typed link blocked by sase-1gs): sase-1gc has the same Mac-offline rollout shape; do both when the Mac is online.

## Lineage

```mermaid
flowchart TD
    n0["sase-1gr: Converge apollo and the Mac onto the macro rename: chezmoi update, ~/sase/macros, sase-macro-lsp, and a macros-capable sase [ready]"]
```
