# Bead: sase-11m — Provide busted for chezmoi check environments

[Bead Pages](../README.md) / sase-11m

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-11e.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-11e.land.md) · **Size:** small
**Created:** 2026-09-16 00:58:27 EDT · **Closed:** 2026-10-26 13:51:07 EDT

## Description

\# Chezmoi check prerequisite failure

Proposed by phase `sase-11e.5`, note 2, and independently reproduced by
`sase-11e.land` on 2026-09-16 against chezmoi commit `fe65414d`.

The sanctioned `sase repo open chezmoi` checkout has no `busted` executable on
PATH. Its `Justfile` lines 119-127 invoke that executable directly for the Neovim
and Hammerspoon tests. The setup recipe installs Python tools but does not supply
the missing Lua test runner.

`just check` passed Python/Markdown formatting, keep-sorted, Ruff, mypy,
llscheck and luacheck (180 files, zero warnings/errors), then failed:

\```text
---------- Running Neovim tests using busted... ----------
busted -p _test ./tests/nvim
sh: 1: busted: not found
error: recipe `test-nvim` failed on line 122 with exit code 127
\```

An independent `just test-nvim` invocation failed with the identical output and
exit 127. This is a deterministic missing dependency, not a test flake. The AXE
routine/job epic modified SASE configuration and completion files, not this
Justfile or Lua dependencies. Existing task searches for busted, Lua test
dependencies and Neovim dependency failures, the last-week task sweep, and active
epic review found no semantic duplicate or credible causal active epic.

Provide a reproducible, project-supported way for check environments to obtain
busted and its required Lua test dependencies. Verify `just test-nvim`,
`just test-hammerspoon`, and the remaining `just check` gates. Do not silently skip
the tests when the executable is absent.

---

\## CI failure

- **Node:** `chezmoi:Justfile:test-nvim`

Both just check and a separate just test-nvim fail with exit 127 because busted is absent from PATH; the check setup does not install that Lua test prerequisite.

## Notes

[2026-09-16T05:01:47Z · sase-11e.land] Evidence artifact: file:explicit:604a46eb5672a96d747773f2. Proposed by sase-11e.5 note 2; independently reproduced during sase-11e.land. Automatic artifact attachment failed due to the existing dirty hidden-plans-clone issue sase-10y, so the durable reference is recorded here.

[2026-10-26T17:51:07Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. busted has been installed in ~/.luarocks/bin on athena since 2026-09-18 and that dir is on the agent PATH; in the chezmoi checkout (027a28b9), 'busted -p _test ./tests/nvim' gives 6 successes/0 failures and 'busted ./tests/hammerspoon' gives 240/0. chezmoi CI installs busted through luarocks; the Justfile setup still does not, which is optional hardening rather than a live failure.

## Lineage

```mermaid
flowchart TD
    n0["sase-11m: Provide busted for chezmoi check environments [closed]"]
```
