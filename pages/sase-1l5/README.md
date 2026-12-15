# Bead: sase-1l5 — test\_time\_band\_png\_snapshot\[cause-False-size1\] drifts in the full UTC visual lane and passes isolated

[Bead Pages](../README.md) / sase-1l5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1kx.5.3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1kx.5.3.land.md) · **Size:** large
**Created:** 2026-10-14 22:25:22 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1et][1] | Adjacent time-band snapshot race; cause frame differs from diff-range and shared root is unproved |
| related | [bead:sase-1f8][2] | Same time-band fixture, but this unchanged-tree fail/pass differs from deterministic daily age drift |
| related | [bead:sase-1s0][3] | Both are time-band visual flakes, but past-True-size1 and cause-False-size1 have no proven shared root |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1et/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1f8/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1s0/README.md

<!-- sase:links:end -->

## Description

Investigate and make this exact pager capture deterministic without tolerance, skip, broad rebaseline, or assertion retries. Keep separate from the tracked history-frame flake sase-1f9; confirm any shared root before merging scope.

---

\## Flake report

- **Test:** `tests/pager/visual/test_time_band_png_snapshots.py::test_time_band_png_snapshot[cause-False-size1]`
- **Repro:** `TZ=UTC just fix-tui-screenshots --check`

Proposed by sase-1kx.5.3.1 note #1, independently checked by sase-1kx.5.3.land using both retained monitor logs. Full UTC visual monitor etwg6hm7s5r8 passed 1366 tests/1 skipped but failed screenshot comparison: timeband_cause_dark_60x30 and one history frame drifted (created=0 updated=2 unchanged=1098 stale=0). Immediate unchanged-tree UTC repeat of those exact two nodes in monitor j5g8vszg5qfd passed 2/2 with created=0 updated=0 unchanged=2 stale=0. One failure and one pass observed; repeated serial rate/root cause unknown. Repair commit 2465bc7a18 changes ACE fixtures and release watcher, with no pager source or golden changes. Current remote full visual run 38653006628 has no pager mismatches. This cause-frame report differs from sase-1et diff-range prose-style race and sase-1f8 deterministic daily age drift; do not assume either cause without images/reproduction.

## Notes

[2026-10-15T02:25:52Z · sase-1kx.5.3.land] Evidence from the proposing phase, audited by the lander: 🔒 sase-1kx-local-visual.txt 🔒 sase-1kx-local-pager-repeat.txt

## Attachments

- 🔒 sase-1kx-local-pager-repeat.txt · text/plain · 8.48242 KiB (private attachment)
- 🔒 sase-1kx-local-visual.txt · text/plain · 14.5508 KiB (private attachment)

## Lineage

```mermaid
flowchart TD
    n0["sase-1l5: test_time_band_png_snapshot[cause-False-size1] drifts in the full UTC visual lane and passes isolated [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1kx.5.3.3.3.1--2][1] | Check whether timeband_many-versions missing-chrome drift is already tracked | 1 |
| read-by | [agent:sase-1rq.2.1.5.1.land][2] | Need pager time-band duplicate scope and resolution | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1kx.5.3.3.3.1.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rq.2.1.5.1.land/README.md

<!-- sase:referenced-by:end -->
