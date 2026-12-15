# Bead: sase-1g5 — test\_slow\_mount\_state\_read\_does\_not\_block\_app\_key\_dispatch raises FrontmatterPanel NoMatches under xdist

[Bead Pages](../README.md) / sase-1g5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.50--e` · **Size:** large
**Created:** 2026-10-04 18:28:19 EDT · **Closed:** 2026-10-26 13:59:14 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1fy][1] | Same FrontmatterPanel.on_mount NoMatches('#frontmatter-raw') under xdist; different pytest node so this stays node-specific |
| related | [bead:sase-1gg][2] | Same missing-widget class under a parallel just check; different pytest node |
| related | [bead:sase-j7][3] | Open parallel-lane flake-class epic; this node is not named there and is not confirmed to be process-global state |
| related | [bead:sase-pe][4] | Closed node-specific bead for a different test with the same missing-widget symptom; that close does not cover this node |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1fy/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1gg/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pe/README.md

<!-- sase:links:end -->

## Description

tests/ace/tui/test_startup_stopwatch_live_update.py::test_slow_mount_state_read_does_not_block_app_key_dispatch
fails under the parallel just-check lane with FrontmatterPanel.on_mount
NoMatches('#frontmatter-raw'), then passes in isolation on the same tree.

\## Flake report

- **Test:** `tests/ace/tui/test_startup_stopwatch_live_update.py::test_slow_mount_state_read_does_not_block_app_key_dispatch`
- **Repro:** `sase tool run check` (middle-gear 4-worker scoped suite)

ToolRun 95848edc688de198b14a927ab1a120a3 (2026-10-04T21:48:35Z, monitor pytnjnf1hewh)
failed this node during `just check` while verifying restart-wait launch blockers.
Stack: FrontmatterPanel.on_mount queries `#frontmatter-raw` and raises
`textual.css.query.NoMatches` on `FrontmatterPanel(id='frontmatter-panel', classes='hidden')`.
Isolation rerun on the same dirty tree passed in 10.5s
(`.venv/bin/python -m pytest -q tests/ace/tui/test_startup_stopwatch_live_update.py::test_slow_mount_state_read_does_not_block_app_key_dispatch`
together with the unrelated deck-spread flake node). The restart-wait change does not
touch `frontmatter_panel.py`. Same missing-widget symptom as sase-1fy / sase-pe, different
pytest node. Closed sase-pe does not cover this node.

---

\## Flake report

- **Test:** `tests/ace/tui/test_startup_stopwatch_live_update.py::test_slow_mount_state_read_does_not_block_app_key_dispatch`
- **Repro:** `sase tool run check`

tests/ace/tui/test_startup_stopwatch_live_update.py::test_slow_mount_state_read_does_not_block_app_key_dispatch
fails under the parallel just-check lane with FrontmatterPanel.on_mount
NoMatches('#frontmatter-raw'), then passes in isolation on the same tree.

\## Flake report

- **Test:** `tests/ace/tui/test_startup_stopwatch_live_update.py::test_slow_mount_state_read_does_not_block_app_key_dispatch`
- **Repro:** `sase tool run check` (middle-gear 4-worker scoped suite)

ToolRun 95848edc688de198b14a927ab1a120a3 (2026-10-04T21:48:35Z, monitor pytnjnf1hewh)
failed this node during `just check` while verifying restart-wait launch blockers.
Stack: FrontmatterPanel.on_mount queries `#frontmatter-raw` and raises
`textual.css.query.NoMatches` on `FrontmatterPanel(id='frontmatter-panel', classes='hidden')`.
Isolation rerun on the same dirty tree passed in 10.5s
(`.venv/bin/python -m pytest -q tests/ace/tui/test_startup_stopwatch_live_update.py::test_slow_mount_state_read_does_not_block_app_key_dispatch`
together with the unrelated deck-spread flake node). The restart-wait change does not
touch `frontmatter_panel.py`. Same missing-widget symptom as sase-1fy / sase-pe, different
pytest node. Closed sase-pe does not cover this node.

## Notes

[2026-10-26T17:59:14Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 69b492c278 (2026-10-05T16:48Z) catches NoMatches in FrontmatterPanel.on_mount, the exact stack of the single 10-04 failure; no recurrence.

## Lineage

```mermaid
flowchart TD
    n0["sase-1g5: test_slow_mount_state_read_does_not_block_app_key_dispatch raises FrontmatterPanel NoMatches under xdist [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1eq.5.1.land][1] | Decide whether FrontmatterPanel NoMatches follow-ups from sase-1eq.5.1 phases duplicate these flake tasks | 1 |
| read-by | [agent:toobig-am.archive_controller_build.0][2] | Need to check whether an existing active TUI test-flake effort causally owns the Archive focus failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1eq.5.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-am.archive_controller_build.0/README.md

<!-- sase:referenced-by:end -->
