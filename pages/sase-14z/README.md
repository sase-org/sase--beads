# Bead: sase-14z — test\_usage\_only\_changes\_do\_not\_move\_control\_row fails intermittently as proc-indicator appears mid-test

[Bead Pages](../README.md) / sase-14z

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.0s.f0.f0.w2.w0` · **Size:** large
**Created:** 2026-09-20 23:15:11 EDT · **Closed:** 2026-10-27 09:02:19 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-120][1] | same fail-under-load, pass-in-isolation class, different test |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-120/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_usage_header.py::test_usage_only_changes_do_not_move_control_row`
- **Repro:** `.venv/bin/python -m pytest tests/ace/tui/test_usage_header.py -q -p no:randomly`

Fail/pass observations, fail rate, and serial vs parallel: full-file serial run failed 3 of 4 times on the same tree; a rerun on the unchanged tree passed (24 passed). The test also passes in isolation and in a 14-test prefix selection. Failure is `assert _top_bar_regions(page) == before` with `proc-indicator: (98, 1, 5, 1)` vs `(103, 1, 0, 0)` — an ACE-owned background proc appeared mid-test while usage variants were applied. The test pins claude/grok usage entries only, so the proc source is environmental or leaked from an earlier test in the same process, not the test's own fixtures. Observed while implementing plan:202609/muse_icon_visibility.md; the change under test (muse badge/color) is unrelated to proc counting. Possible kin: sase-120 and sase-121 (fail under load, pass in isolation).

---

\## Flake report

- **Test:** `tests/ace/tui/test_usage_header.py::test_usage_only_changes_do_not_move_control_row`
- **Repro:** `.venv/bin/python -m pytest tests/ace/tui/test_usage_header.py -q -p no:randomly`

Full-file serial run failed 3 of 4 times on the same tree; a rerun on the unchanged tree passed (24 passed). Passes in isolation and in a 14-test prefix selection. Failure: assert _top_bar_regions(page) == before with proc-indicator (98,1,5,1) vs (103,1,0,0) — an ACE-owned background proc appeared mid-test. Test pins claude/grok usage entries only; proc source is environmental or leaked from an earlier test in the same process. Observed while implementing plan:202609/muse_icon_visibility.md; the muse badge/color change is unrelated to proc counting.

## Notes

[2026-10-27T13:02:19Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_usage_only_changes_do_not_move_control_row has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## +1 Evidence

> **+1** by `sase-11y.10.1.3.1.land` · 2026-09-21 02:50:52 EDT
> **Observed since:** 2026-09-21 01:55:46 EDT
>
> Independent reproduction while landing sase-11y.10.1.3.1 (2026-09-21): the diff-scoped lane (just test-scoped, 15374 passed) failed only this node. On clean HEAD b87c8e3ee via git stash, isolated serial runs of the single node failed 1/8 (pass on the other 7); on the landing tree it passed then failed back-to-back unchanged. Diff touches only axe/notifications/CLI parser code, nothing in the ACE header.

## Lineage

```mermaid
flowchart TD
    n0["sase-14z: test_usage_only_changes_do_not_move_control_row fails intermittently as proc-indicator appears mid-test [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jw.2][1] | Check whether existing task tracks current check timeouts under host load | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jw.2/README.md

<!-- sase:referenced-by:end -->
