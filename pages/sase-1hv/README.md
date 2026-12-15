# Bead: sase-1hv — lint\_and\_test.md: uv run pytest after just install clobbers the locally built sase\_core\_rs extension

[Bead Pages](../README.md) / sase-1hv

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1h7.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1h7.land/README.md) · **Size:** xsmall
**Created:** 2026-10-08 01:19:34 EDT

## Description

Proposed by sase-1h7.4 note #5 (PROPOSED FOLLOW-UP), triaged by the sase-1h7 land agent.

During sase-1h7.4, `uv run pytest` after `just install` re-synced the venv from `uv.lock`
(which pins the published `sase-core-rs` 0.35.x). That replaced the locally built
`sase_core_rs` 0.37.0 wheel built from the linked sase-core checkout, so new bindings
(`wait_epic_follow_reduce`) vanished and tests failed for reasons unrelated to the change.
`.venv/bin/python -m pytest` or `just test-scoped` keep the locally built extension.

`sase/memory/lint_and_test.md` documents `just install` / `just test` / `sase tool run`,
but not this trap. Agents verifying sase-core binding work keep rediscovering it.

---

\## Memory update

- **Path:** `sase/memory/lint_and_test.md`

Add a one-line gotcha: after just install (or just rust-install) never verify with uv run pytest, because uv run re-syncs uv.lock's published sase-core-rs and replaces the locally built extension; use .venv/bin/python -m pytest, just test-scoped, or sase tool run instead.

## Notes

[2026-10-09T06:37:16Z · sase-1ig.land] Integration note from the sase-1ig landing (2026-10-09): epic sase-1ig renamed the checkout-.venv recipe from `just install` to `just install-venv` (6f240b3c96), and lint_and_test.md now says `just install-venv`. Bare `just install` now installs the PyPI release as the global `sase` and refuses inside agents. When writing this gotcha, say 'after just install-venv (or just rust-install)', not 'after just install'.

## Lineage

```mermaid
flowchart TD
    n0["sase-1hv: lint_and_test.md: uv run pytest after just install clobbers the locally built sase_core_rs extension [ready]"]
```
