# Bead: sase-1np — Tests read ambient SASE\_TUI\_PERF/SASE\_TUI\_GC\_CENSUS, so three TUI nodes fail in every agent shell

[Bead Pages](../README.md) / sase-1np

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1nn.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nn.land.md) · **Size:** small
**Created:** 2026-10-23 18:18:24 EDT · **Closed:** 2026-10-24 02:39:58 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-19g][1] | Same class: tests/conftest.py does not scrub an ambient agent env var (SASE_FINALIZER_OWNED_TURN there); a shared scrub list would fix both |
| related | [bead:sase-1ic][2] | test_app_import_budget is the fourth node in the same KNOWN cluster but still fails with the env unset; it stays on sase-1ic |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-19g/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ic/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `tests/conftest.py (no scrub of SASE_TUI_PERF / SASE_TUI_GC_CENSUS); src/sase/main/ace_tmux_support.py:16 _PROFILING_ENV_DEFAULTS; src/sase/ace/tui/util/gc_policy.py:52 ENV_CENSUS`

SASE agent shells inherit `SASE_TUI_PERF=1` and `SASE_TUI_GC_CENSUS=1` (ACE's tmux launcher seeds `SASE_TUI_PERF` through `_PROFILING_ENV_DEFAULTS` in `src/sase/main/ace_tmux_support.py:16`; `SASE_TUI_GC_CENSUS` is read as `ENV_CENSUS` in `src/sase/ace/tui/util/gc_policy.py:52`). `tests/conftest.py` scrubs ambient `GIT_CONFIG_*` but never these two, so three TUI nodes fail in every such shell and pass once the variables are unset (verified 2026-10-23 on master 62c5934eb6, sase_14 workspace venv):

\```bash
A="tests/ace/tui/util/test_gc_policy.py::test_freeze_happens_once tests/ace/tui/util/test_gc_policy.py::test_census_off_by_default tests/ace/tui/test_statistics_perf.py::test_populated_perf_renderable_covers_every_panel"
.venv/bin/python -m pytest $A -q                                          # 3 failed
env -u SASE_TUI_PERF -u SASE_TUI_GC_CENSUS .venv/bin/python -m pytest $A -q  # 3 passed
\```

Failure messages with the variables set:
- `test_freeze_happens_once`: `assert 3 == 2` on `_Collector.collections` (the census adds a collection).
- `test_census_off_by_default`: `Left contains one more item: {'event': 'tui_gc_census', ...}`.
- `test_populated_perf_renderable_covers_every_panel`: `assert 'SASE_TUI_PERF off' in <rendered Statistics perf panel>`.

Fix: scrub `SASE_TUI_PERF` and `SASE_TUI_GC_CENSUS` (and consider the sibling `SASE_TUI_TRACE`, also seeded by `_PROFILING_ENV_DEFAULTS`) in an autouse fixture in `tests/conftest.py`, so tests that need them opt in with `monkeypatch.setenv`. Then confirm the three nodes pass with the variables exported.


Every agent's `sase tool run check` reports these three nodes as KNOWN failures, which hides real regressions in the same files and generates repeat noise. Four phases of epic sase-1nn (sase-1nn.2 note #1, sase-1nn.3 note #1, sase-1nn.4 note #1, sase-1nn.6 note #3) each recorded them as a PROPOSED FOLLOW-UP. CI is unaffected because runners never export these variables. The fourth node in that cluster, `test_app_import_budget`, still fails with the variables unset and belongs to sase-1ic, not this bead.

## Notes

[2026-10-23T22:28:33Z · sase-1nn.land] OWNERSHIP: the ci-reds phase of the nested landing epic under sase-1nn (plan sase_plan_v0_18_1_release_landing, parent_bead sase-1nn) implements this conftest scrub. It needs it to regenerate config_center_statistics_perf_degraded_120x40, which sase-1nn.5 captured under the leaked SASE_TUI_PERF and which is red in Full CI 40024191990. Do not launch this task separately; that epic's land agent closes it with evidence.

[2026-10-24T06:39:58Z · sase-1nn.8.land] Verified resolved by sase-1nn.8.1 commit 43314db7ad: tests/conftest.py scrubs SASE_TUI_PERF, SASE_TUI_GC_CENSUS, and SASE_TUI_TRACE. At master 102c6ee847, all three named nodes pass with all three flags exported (part of 26/26 focused audit) and with all flags unset (3/3). The implementation keeps explicit test opt-in. Parent phase check 22cc107c066ed25a957aaadbe1d95651 had no new failures. Landing audit file:explicit:8e0989eee98b211b259bfe9b. Same defect independently filed as sase-1nq.

## Lineage

```mermaid
flowchart TD
    n0["sase-1np: Tests read ambient SASE_TUI_PERF/SASE_TUI_GC_CENSUS, so three TUI nodes fail in every agent shell [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1nn.8.1][1] | Need task scope for ambient env leak | 1 |
| read-by | [agent:sase-1om.6--2][2] | Check whether this task tracks the clean-base TUI rendering failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nn.8.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1om.6.md

<!-- sase:referenced-by:end -->
