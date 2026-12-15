# Bead: sase-1x8 — sase footprint show \<area\> says 'No evidence' and 0 uses for areas that are used

[Bead Pages](../README.md) / sase-1x8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1m3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1m3/README.md) · **Size:** small
**Created:** 2026-12-12 09:03:25 EST · **Closed:** 2026-12-12 10:46:28 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1p8][1] | Found ahead of the first Footprint review; fix before trusting its Cold list |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1p8/README.md

<!-- sase:links:end -->

## Description

`sase footprint show <area>` prints "No evidence for <area> across N observed active days." and "Uses human 0 · agent 0" for every area, including heavily used ones. The area's own summary in the same JSON payload is right.

Evidence (athena, 2026-12-12): `sase footprint show tui.leader` says no evidence and 0 uses, while `sase footprint show tui.leader -f json` has `area_summary.used = 13` of 31, and `sase footprint list` shows `tui.leader 13/31 41%`. `cli.bead` behaves the same (12/224 used).

Cause: the area card's `row` is a placeholder with `state: ""`, zero `uses` and an empty `daily_series`. `src/sase/footprint/render/_report.py` renders that row through the per-feature evidence sentence, whose fallthrough branch is "No evidence for ...". The rich and markdown renderers are both affected.

Fix: for `kind: area` cards, build the sentence from `area_summary` (used/total and recency buckets) and drop the zero Uses line, or have sase-core fill the area row. Add a test with a used area.

---

\## Bug

- **Location:** `src/sase/footprint/render/_report.py (evidence sentence fallthrough) and the sase-core footprint_card area row`

sase footprint show tui.leader; compare with sase footprint show tui.leader -f json (area_summary.used) and sase footprint list -A tui.leader

Every area card in the CLI reads as unused, including the most-used TUI areas.

## Notes

[2026-12-12T15:46:28Z · sase-1xa.3] Fixed in sase-1xa.3. 'sase footprint show <area>' now renders area_summary in rich and markdown: used/total, actor, window, observed active days, recency buckets, largest unused. No 'No evidence' sentence and no zero Uses line; JSON is unchanged. Verified on athena's live ledger: cli.bead shows '12/224 used, 5%, by you, last 60d, 45 observed active days' (rich) and tui.leader shows 14/31 for everyone over all days (markdown). tests/footprint/test_report.py covers a used area in all three formats through the real ledger; tests/footprint/test_card_render.py covers actor, window, and the empty-unused case.

## Lineage

```mermaid
flowchart TD
    n0["sase-1x8: sase footprint show &lt;area&gt; says 'No evidence' and 0 uses for areas that are used [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1m3][1] | Check status and links after a timed-out batch | 1 |
| read-by | [agent:research.6j.grk][2] | Need remaining candidate details after stale-CI filtering | 1 |
| read-by | [agent:research.6j.mus][3] | Review task beads for real bugs for epic ranking | 1 |
| read-by | [agent:sase-1xa.3][4] | Phase closes this task bead; need its scope | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1m3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.mus/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.3/README.md

<!-- sase:referenced-by:end -->
