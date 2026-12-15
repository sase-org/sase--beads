# Bead: sase-1cs — Pin or bound Textual for .\[dev\] so CI shards stop drifting from workspace venvs

[Bead Pages](../README.md) / sase-1cs

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0u5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0u5.md) · **Size:** medium
**Created:** 2026-09-29 17:45:36 EDT · **Closed:** 2026-10-29 19:06:31 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-vr][1] | Adjacent determinism defect: sase-vr covers ruff/mypy from uv.lock, this bead covers the Textual dev/CI split and install-upgrade semantics |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vr/README.md

<!-- sase:links:end -->

## Description

Decide between pinning/bounding Textual for .[dev] and having `just install` upgrade already-installed deps.

The fast shards resolve the newest Textual (8.2.8) from unpinned `textual[syntax]>=0.45.0`, while agent workspace venvs keep 8.0.1 and only the `visual` extra pins 8.0.1. Result: CI-only failures agents cannot reproduce locally (Master Gate root cause 4, 202609/fix_master_gate_ci.md: tests/ace/tui/command_line/test_chrome_layout.py failed 9/9 sampled CI runs, passed locally, because the recompose-wait helpers were vacuous under 8.2.x layout timing). The test was hardened to converge under both versions, but the drift remains for the next behavioral delta.

Related but distinct: sase-vr (lint toolchain from uv.lock) covers ruff/mypy determinism, not the Textual dev/CI split or install-upgrade semantics.

---

\## Bug

- **Location:** `pyproject.toml textual[syntax]>=0.45.0 (unpinned) vs visual extra pin textual==8.0.1; just install does not upgrade already-installed deps`

Fresh .[dev] resolve installs Textual 8.2.8 and tests/ace/tui/command_line/test_chrome_layout.py fails (assert 200 == 96); the same tree passes on Textual 8.0.1 workspace venvs. Test hardened to converge under both; the drift itself remains.

## Notes

[2026-10-29T23:06:31Z · sase-1pn.land] The dev toolchain pins and formatter/lock guards are present in landed commit 995c451c38. Primary wrapped check passed as ToolRun 95cc2429d044090509d7d137619d9c36, including the pinned Textual/Ruff/mypy environment and project checks.

## +1 Evidence

> **+1** by `sase-1nn.land` · 2026-10-23 18:21:55 EDT
> **Observed since:** 2026-10-23 17:02:07 EDT
>
> Independent recurrence found by the sase-1nn land agent on 2026-10-23. tests/ace/tui/test_custom_gate_modal_sizing.py::test_compact_scroll_refits_after_resize failed in every Master Gate shard 8 and every Full CI test lane (3.12/3.13/3.14) from 1a3a7022d1 through 62c5934eb6, e.g. Master Gate 40021072711 job 120645673493 and Full CI 40002969417. CI installs textual==8.2.8 from the unpinned .[dev] resolve. The node passed 6/6 locally on the workspace venv's 8.0.1 and failed 5/5 in a fresh 'uv pip install --no-sources -e .[dev]' venv (8.2.8). Root cause: Textual 8.2 debounces App Resize behind a 1/120s timer, and Screen.size now derives from App.size, so the test's terminal-size wait passed before the screen reflowed. Impact: phase sase-1nn.4 verified a fix locally that stayed red in CI for about 7 hours and blocked the 0.18.1 release. The test helper fix is planned as a nested epic phase of sase-1nn; the drift itself remains.

## Lineage

```mermaid
flowchart TD
    n0["sase-1cs: Pin or bound Textual for .[dev] so CI shards stop drifting from workspace venvs [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.cld][1] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:research.34.grk][2] | Map current Master Gate lint and test failures to existing CI beads | 1 |
| read-by | [agent:sase-1lh.1][3] | Determine whether existing tasks cover the exact clean-base Python 3.14 rendering and local scoped-check failures | 1 |
| read-by | [agent:sase-1pn.4][4] | Need both assigned task descriptions and notes before resolving their phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.34.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1lh.1/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pn.4/README.md

<!-- sase:referenced-by:end -->
