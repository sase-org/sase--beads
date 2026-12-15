# Bead: sase-fy — Break up the 497-module src/sase import cycle

[Bead Pages](../README.md) / sase-fy

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-fp.8.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fp.8.3/README.md) · **Size:** large
**Created:** 2026-08-06 02:32:33 EDT · **Closed:** 2026-08-06 15:15:39 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-kf][1] | closed as canceled on 2026-08-06; it proposed breaking the single 497-module src/sase import cycle to make static test selection precise. Different motivation (selection precision, not ACE startup) and different remediation, but the same... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kf/README.md

<!-- sase:links:end -->

## Description

src/sase has a single import cycle spanning 497 modules, which the epic plan for sase-fp (Test suite Tier 1 -- two-speed verification with diff-scoped test selection) identified as the root cause of static import-graph-based test selection being unsound: any module inside the cycle transitively 'imports' every other module in the cycle, so a change anywhere in it selects far more tests than the change actually touches (or, if broken apart naively, could miss tests). Breaking the cycle into smaller, real dependency components would let static selection be both cheaper and more precise. Proposed by epic sase-fp's land phase (sase-fp.8.3); named directly in the epic plan plans:202608/test_suite_tier1.md.

## Notes

[2026-08-06T19:15:39Z · uc] Backlog triage 2026-08-06 (master 25285417d): NOT closed because it is invalid. Epic sase-fp's plan (plans:202608/test_suite_tier1.md) correctly names the single 497-module import cycle in src/sase as the reason static import-graph selection is imprecise — anything inside the cycle transitively imports everything else in it. It lost its slot on shape rather than merit: it is sized large, it is the only bead in this backlog that would restructure the package layout, and 'break it apart naively' is explicitly called out as capable of making selection MISS tests, so it needs a design and a staged migration rather than a task worker. The right next step if the owner wants it is /sase_plan, not 'sase bead work'. Note the payoff is bounded by what the two-speed lane already achieves — worth measuring the current escalation and selection rates first (just selection-health) to decide whether the imprecision is actually costing enough to justify an epic.

## +1 Evidence

> **+1** by `sase-g3.land` · 2026-08-06 11:14:18 EDT
>
> Epic sase-g3 measured the cost of this import cycle directly, and it survives the epic's own mitigation. 'just selection-backtest' replays real commits and compares the diff-scoped selection against per-test coverage ground truth; with --include-descendant-baseline over the last 100 commits at 625b5cac40fb, closure-only recall is perfect on 29 of 31 usable commits but still blind-spots on two AFTER phase compensate's no-baseline-depth-boost (depth+1) is active: 9a366e0d6c5a 'fix(ace): resolve Artifacts project scope through project refs' at 57.1% recall (missed 9 of 21 ground-truth test files) and 840cdff10664 'fix(commit-finalizer): break async-wait deadlock in finalizer passes' at 85.7% (missed 1 of 7). Both fit the widely-executed-but-shallowly-imported shape this bead names as root cause. The sharpest case is src/sase/ace/tui/_app_layout.py, where 42 of 91 covering test files stay outside the depth-3 closure. Phase compensate measured and REJECTED the obvious workaround: directory-mirror expansion of tests/ace/tui/** is 831 files = 35.7% of the suite, above the 0.25 escalation ratio, so it degenerates into a full run. Depth is therefore exhausted as a lever short of breaking the cycle. Proposed by sase-g3.3/sase-g3.5, corroborated at land time by sase-g3.land.

## Lineage

```mermaid
flowchart TD
    n0["sase-fy: Break up the 497-module src/sase import cycle [closed]"]
```
