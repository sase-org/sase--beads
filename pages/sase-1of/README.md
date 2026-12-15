# Bead: sase-1of — Full CI visual-test red: 7 Statistics pane PNG goldens drifted after the project language breakdown (ba59799ce9)

[Bead Pages](../README.md) / sase-1of

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.14m](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.14m.md) · **Size:** small
**Created:** 2026-10-26 14:03:13 EDT · **Closed:** 2026-10-26 15:40:12 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1oe][1] | Active E2-unblock epic whose phase sase-1oe.4 must prove a green master; a red Full CI visual-test blocks ci_watch release prerequisites, so coordinate before regenerating goldens |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1oe/README.md

<!-- sase:links:end -->

## Description

Full CI is red on master HEAD 60832648be (run 40347322042, 2026-10-26): the
`full / visual-test` job fails `just fix-tui-screenshots` drift with
`counts: created=0 updated=7 unchanged=1119 stale=0`. All 7 drifting goldens are the
Admin Center Statistics pane PNGs in
`tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics.py`:

- config_center_statistics_projects_120x40.png
- config_center_statistics_projects_narrow_90x30.png
- config_center_statistics_help_120x40.png
- the projects_model / projects_repo / projects_patch / projects_single scenes

Found during the 2026-10-26 task-bead backlog triage; the CI-bead triage helper also
reproduced all 7 failures locally (TZ=UTC -m visual), with 4-9% of pixels changed on
the Projects views. The previous Full CI green was 7423fa8380 (2026-10-25).

Likely cause: ba59799ce9 (2026-10-25, "feat(stats): add project language breakdown
with rows card and repo LANGUAGE column") and its follow-ups ce75abd76f / 49b1b9088b
changed the Statistics Projects rendering (src/sase/stats/render/*) without
regenerating the Statistics pane PNG goldens. None of these came from an epic phase.

Fix: inspect the actual/expected/diff artifacts and confirm the drift is exactly the
intended language-breakdown/LANGUAGE-column change (not a layout regression). Then
regenerate only those goldens through the visual-maintenance path (`just
fix-tui-screenshots`, TZ=UTC), run the Statistics visual file, and confirm a fresh Full CI
visual-test is green. Full CI is a ci_watch release prerequisite, so this blocks
releases.

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics.py::test_config_center_statistics_projects_png_snapshot`

Deterministic golden drift: Full CI run 40347322042 at 60832648be reports updated=7 for exactly the config_center_statistics_* goldens, and the triage helper reproduced all 7 locally under TZ=UTC -m visual. The goldens predate ba59799ce9, which changed the Statistics Projects rendering.

## Notes

[2026-10-26T19:40:12Z · sase-1oh.1] sase-1oh.1 verified the seven Statistics goldens match the intended project language breakdown and repo LANGUAGE column. TZ=UTC .venv/bin/python -m pytest -m visual tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics.py reproduced 7 drift failures; inspected the generated images. TZ=UTC just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics.py updated only those 7 (created=0, unchanged=17, stale=0); the targeted 7-node verification passed. TZ=UTC and TZ=America/New_York just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics.py each passed all 24 items clean with no unstable captures. sase tool run check 2149b768c8d9963f226a38577c3e6541 succeeded; test-scoped escalated to the full suite.

## Lineage

```mermaid
flowchart TD
    n0["sase-1of: Full CI visual-test red: 7 Statistics pane PNG goldens drifted after the project language breakdown (ba59799ce9) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1oh.1][1] | Confirm owned visual task closure | 2 |
| read-by | [agent:toobig-8q.statistics_pane_helpers.0][2] | Check whether the recent Statistics visual-test task has any causal link to the unrelated toobig failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1oh.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8q.statistics_pane_helpers.0/README.md

<!-- sase:referenced-by:end -->
