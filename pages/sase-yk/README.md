# Bead: sase-yk — Chop subprocesses pay ~0.4s per tick importing gate\_shell.models/agent/xprompt for two symbols in gate\_shell.state

[Bead Pages](../README.md) / sase-yk

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0a9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0a9.md) · **Size:** large
**Created:** 2026-09-08 18:05:56 EDT · **Closed:** 2026-11-17 11:04:22 EST

## Previously Closed

> ↺ Closed 2026-09-18T18:52:08Z · canceled
>
> Stale task bead swept from triage.
>
> Reopened 2026-11-15T12:04:24Z by a +1 from @1ci

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-kf][1] | sase-kf (closed/canceled) tracked the analogous sase.ace import-graph reduction for ACE startup; same finding class, different package and entry point (chop subprocesses, not the TUI) |
| related | [bead:sase-ou][2] | sase-ou is the done precedent: it made sase/core/__init__.py lazy via sase._lazy_exports for the same eager-package-init tax; this bead applies the same class of fix to sase.gate_shell (and evaluates sase.agent) |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kf/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ou/README.md

<!-- sase:links:end -->

## Description

Discovered while planning the wait_checks chop realpath-churn fix (tale plan
"Remove O(waiters × artifacts) realpath churn from wait-dependency resolution").

Every AXE chop runs as a fresh subprocess, so its import cost is paid on every tick.
For `sase_chop_wait_checks`, `python -X importtime -c "import
sase.scripts.sase_chop_wait_checks"` (athena, 2026-09-08, loadavg ~44/64) measures
~544ms of cumulative import self-time, of which ~415ms comes from
`sase.core.wait_dependency_resolution` — almost entirely via one tiny import:

  `wait_dependency_resolution/_artifact_state.py` does
  `from sase.gate_shell.state import TERMINAL_GATE_STATES, is_real_gate_member`
  (two small symbols in a 90-line module), but importing any `sase.gate_shell.*`
  submodule executes `sase/gate_shell/__init__.py`, which eagerly imports
  `sase.gate_shell.models` (~395ms cumulative) and drags in `sase.agent` →
  `sase.agent.multi_prompt` → `sase.xprompt` (~258ms) plus jsonschema and jinja2.
  `sase.gate_shell.state` itself also imports `sase.agent.status_buckets`, which
  triggers the `sase.agent` package `__init__`.

The wait_checks chop is fs-triggered with a 120s quiet backstop, so under agent load
this ~0.4-0.5s tax recurs continuously, and it inflates further on loaded/low-resource
hosts (import time scales with CPU contention). Other chop subprocesses and short-lived
CLI entry points that touch these packages pay the same tax.

Remediation direction (root cause is measured; strategy has design leeway, hence
large): apply the sase-ou pattern — closed task sase-ou made `sase/core/__init__.py`
lazy via `sase._lazy_exports` (lazy_getattr/lazy_dir) — to `sase/gate_shell/__init__.py`
(and evaluate `sase/agent/__init__.py`), or otherwise decouple light leaf modules like
`sase.gate_shell.state` / `sase.agent.status_buckets` from their packages' heavy eager
`__init__` imports. Re-measure with `-X importtime` after; the wait_checks chop importer
should drop from ~544ms to roughly the ~130ms non-gate_shell remainder.

---

\## Bug

- **Location:** `src/sase/core/wait_dependency_resolution/_artifact_state.py imports sase.gate_shell.state; sase/gate_shell/__init__.py eagerly imports models`

python -X importtime -c 'import sase.scripts.sase_chop_wait_checks' — ~544ms total, ~395ms under sase.gate_shell.models, ~258ms under sase.xprompt

Every fs-triggered wait_checks tick (120s max quiet) and every other chop subprocess importing these packages pays ~0.4-0.5s of startup, worse under load — exactly the low-resource/high-load hosts where prompt wait resolution matters most

## Notes

[2026-11-17T16:04:22Z · 1dg] Backlog triage: gate_turn now loads exports lazily (10c55dbe30); -X importtime on the wait_checks chop at HEAD shows sase.gate_turn at 0.2ms and xprompt/gate models not imported. The chop still costs ~681ms via a different path (bead.stranded_facts -> sase.finalizers, ~315ms), which is a separate issue.

## +1 Evidence

> **+1** by `1ci` · 2026-11-15 07:04:24 EST
> **Observed since:** 2026-11-15 06:57:49 EST
>
> Approved plan plan:202611/wait_checks_tick_cost.md independently reproduces the same eager import graph cost after this task closed: apollo measures 1.7–1.9 s startup per wait_checks tick (about a quarter of a normal tick); sase.core.wait_dependency_resolution costs 1.74 s via _artifact_state -> sase.gate_turn.state -> sase.notification_gates -> sase.macro; wait_marker_scan -> sase.agent.names -> _resume -> sase.macro costs about 1.0 s. During implementation on athena, python -X importtime reports 0.69–0.70 s total for sase.scripts._chop_wait_checks_run. Constant-factor filesystem optimizations leave these imports unchanged. This is the same root cause and remediation as this existing large task, so retain it as the import-decoupling follow-up instead of filing a duplicate. Reproduction: python -X importtime -c "import sase.scripts._chop_wait_checks_run". Profile separate imports in fresh subprocesses and preserve runtime API behavior.
>
> **References:** [plan:202611/wait\_checks\_tick\_cost.md](https://github.com/sase-org/sase--plans/blob/main/202611/wait_checks_tick_cost.md)

## References

- [plan:202611/wait\_checks\_tick\_cost.md](https://github.com/sase-org/sase--plans/blob/main/202611/wait_checks_tick_cost.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-yk: Chop subprocesses pay ~0.4s per tick importing gate_shell.models/agent/xprompt for two symbols in gate_shell.state [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ci][1] | Determine whether the approved import-cost follow-up is a duplicate of the earlier closed task | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1ci/README.md

<!-- sase:referenced-by:end -->
