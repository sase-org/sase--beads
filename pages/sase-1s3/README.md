# Bead: sase-1s3 — Statistics test helper leaves Footprint card loading on real data

[Bead Pages](../README.md) / sase-1s3

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1rq.2.1.4.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1rq.2.1.4.1.land.md) · **Size:** small
**Created:** 2026-11-07 23:38:24 EST

## Description

Proposed by sase-1rq.2.1.4.1.3 note #5. In full contention monitor jc6gbkn1bdjd, test_statistics_footprint.py raised ValueError unknown feature cli:bead.list from a card worker. That phase observed nine real card failures before adding a module-only seam in 4a7ce0f330. Current tests/ace/tui/_statistics_pane_ui_helpers.py::patch_center replaces list/code loaders but not footprint_render.fetch_footprint_card; test_statistics_pane_view_navigation.py and test_statistics_view_number_select.py still use fake rows with the real card loader. Add a coherent default card seam to patch_center, allow explicit overrides, and verify navigation and number selection cannot hit the real backend. Visual helpers do not use this seam. Small scope: known missing dependency injection, no production policy change. All-status searches and last-week sweep found no duplicate or causally related active epic.

---

\## Bug

- **Location:** `tests/ace/tui/_statistics_pane_ui_helpers.py::patch_center`

Use patch_center with its synthetic Footprint rows, navigate to Footprint and select a row; the unpatched fetch_footprint_card sees fake cli:bead.list. Phase .3 recorded WorkerFailed/ValueError and nine card fetch exceptions; current helper still omits the card seam.

Statistics navigation tests perform unintended backend work and can raise worker errors under load.

## Lineage

```mermaid
flowchart TD
    n0["sase-1s3: Statistics test helper leaves Footprint card loading on real data [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--1][1] | Check whether this triaged mechanism recurred in the py312 contention failures | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--2][1] | Need related contention failure mechanisms if they recur in y3mjfk inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--3][1] | Check whether related contention mechanism recurred in przd5aakw2gc inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--4][1] | Check whether related contention failure beads recur in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--5][1] | Check whether related contention failure family recurred in h1tfhztprh27 | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--6][1] | Check whether those related contention failure families recurred in monitor jt48add3fpnw | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--7][1] | Check whether related contention failure beads recur in this commits-pane inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--8][1] | Check whether related contention beads recur in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--9][1] | Check whether related contention failure beads recurred in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--a][1] | Check whether related contention beads recurred in this inventory | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1rq.2.1.4.1.5.2.md

<!-- sase:referenced-by:end -->
