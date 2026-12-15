# Bead: sase-1s9 — tool\_runs\_card\_failed\_120x40 PNG drifted 2.16% in the release.yml rehearsal visual lane, passes in master Full CI

[Bead Pages](../README.md) / sase-1s9

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1s7.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1s7.land.md) · **Size:** large
**Created:** 2026-11-11 03:14:14 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1s1][1] | Sibling advisory visual-lane flake from the same sase-1s7 CI window |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1s1/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_tool_runs_cards.py::test_tool_runs_card_png_snapshots`
- **Repro:** `just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_tool_runs_cards.py`

Proposed by phase bead sase-1s7.4 (note #7, 2026-11-10) and filed by the sase-1s7 land agent.

- FAIL: release.yml rehearsal run 42897628895 at release-please--branches--master 37dfdbc59c, qualify-ci / visual-test job 130121174667 (advisory). `fix-tui-screenshots` check drift reported `tool_runs_card_failed_120x40: updated | changed pixels 32805/1520532 (2.157469%)`, with created=0 updated=1 unchanged=1149.
- PASS: the same node passed in master Full CI 42897320508 at 1df3ade04d. The rehearsal tree is that master plus only the release-please version bump and the sase-core-rs==0.44.2 metadata commit. It also passed in Full CI 42942621559 at 39cdbd548a and 42966182715 at b0f947b91d; that last run's visual-test was red only on a different node, sase-1s1.
- Fail rate: 1 of 4 observed hosted visual lanes. It was not reproduced locally.
- Lead: the failed card shows timings or relative times (laid-out waterfall/Gantt). Check whether a duration or time-band render depends on wall clock or on settle timing.
- Never copy CI candidate PNGs into the tree.

## Lineage

```mermaid
flowchart TD
    n0["sase-1s9: tool_runs_card_failed_120x40 PNG drifted 2.16% in the release.yml rehearsal visual lane, passes in master Full CI [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4a.gem][1] | candidate evaluation for 7 highest impact task beads | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md

<!-- sase:referenced-by:end -->
