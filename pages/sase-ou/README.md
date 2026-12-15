# Bead: sase-ou — sase/core/\_\_init\_\_.py eagerly imports unrelated facades, so every sase.core.\* leaf import pays for all of them

[Bead Pages](../README.md) / sase-ou

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-oc.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oc.land/README.md) · **Size:** large
**Created:** 2026-08-17 16:07:18 EDT · **Closed:** 2026-08-24 13:26:43 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-kf][1] | the analogous import-graph reduction task for sase.ace (780 modules / ~0.42s per 'import sase.ace.tui.app'); same class of finding, different package, and its approach is worth reading before splitting sase.core. |
| related | [bead:sase-yk][2] | sase-ou is the done precedent: it made sase/core/__init__.py lazy via sase._lazy_exports for the same eager-package-init tax; this bead applies the same class of fix to sase.gate_shell (and evaluates sase.agent) |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kf/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yk/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-oc.4 (epic sase-oc, shell completion) as a PROPOSED FOLLOW-UP and triaged by that epic's land agent.

MEASUREMENT (sase-oc.4, 2026-08-17): importing any sase.core.* module executes sase/core/__init__.py, which eagerly imports changespec, patch, clipboard, glossary_facade, paths, shell, and time (~19ms measured). Every completion candidates fast-path provider imports at least one sase.core leaf (sase.core.rust, sase.core.paths, sase.core.project_lifecycle_facade), so all of them pay the full package cost.

IMPACT: the epic plan's latency target for 'sase completion candidates' was a ~20ms interpreter floor plus a ~1.6ms Rust-binding call; measured end-to-end wall time is ~55-90ms, and tests/main/test_completion_candidates_contract.py had to be calibrated to a 150ms budget with an explicit comment pointing at this cause. The same floor is paid by the pre-existing 'sase bead' fast path and by every short-lived CLI invocation.

SCOPE: split sase/core/__init__.py so leaf facades (rust.py, paths.py, state_write_guard.py) can be imported without executing the heavier siblings, or have fast-path callers reach those leaves without triggering the package __init__ eagerly. Re-measure the candidates contract test afterwards and tighten its budget to what the split actually buys.

## Notes

[2026-08-17T20:07:39Z · sase-oc.land] RELATED: sase-kf — the analogous import-graph reduction task for sase.ace (780 modules / ~0.42s per 'import sase.ace.tui.app'); same class of finding, different package, and its approach is worth reading before splitting sase.core.

[2026-08-25T22:03:13Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-kf

## Lineage

```mermaid
flowchart TD
    n0["sase-ou: sase/core/__init__.py eagerly imports unrelated facades, so every sase.core.* leaf import pays for all of them [closed]"]
```
