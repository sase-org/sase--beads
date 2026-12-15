# Bead: sase-16a — Stale help PNG goldens: guide\_agents and keymaps\_changespecs drifted before operator-search work

[Bead Pages](../README.md) / sase-16a

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0pb--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0pb.md) · **Size:** small
**Created:** 2026-09-22 11:13:29 EDT · **Closed:** 2026-09-25 20:55:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-15t][1] | sibling stale-golden report for different PNG nodes; same regeneration remedy, different source drift |
| related | [bead:sase-16c][2] | Both are ToolRun ownership-boundary defects in the same executor (sase.tool.ownership / executor_process); fixes should land together before monitors wrap commands by default |
| related | [bead:sase-16o][3] | Sibling stale-golden report for help guide/keymaps PNG nodes; help_guide_agents drift overlaps and stays owned by sase-16a |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15t/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16c/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16o/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_help_panel.py::test_help_guide_agents_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_help_panel.py::test_help_panel_keymaps_png_snapshot`

`just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_help_panel.py`
regenerates two goldens with content unrelated to the operator-search-motions work:

- `tests/ace/tui/visual/snapshots/png/help_guide_agents_120x40.png`: the Guide
  "Start from the prompt" paragraph now reads "open the prompt bar (pre-filled
  with your last VCS xprompt, if any; `Ctrl+U` clears it) and describe a task"
  where the committed golden has "open the prompt bar and describe a task".
- `tests/ace/tui/visual/snapshots/png/help_keymaps_changespecs_120x40.png`: the
  right column now shows a "Workflows & Agents" section (`r` Run workflow,
  `+` Run an agent, `Space` Repeat last launched VCS xprompt, `Ctrl+G` Edit
  last VCS xprompt, `@` Restore stashed prompt) where the committed golden has
  older rows (`Space` Run agent (home), no `r`/`Ctrl+G` rows, no section
  header).

Both regenerations were reverted to keep the operator-search diff clean. The
fix is to regenerate these two goldens deliberately and inspect the diff
against the guide-text and keymap-binding sources that drifted (likely the
prompt-bar pre-fill and Space-repeats-last-xprompt work).

Reproduced deterministically via a targeted `just fix-tui-screenshots` run on
2026-09-22 (run-dir `.pytest_cache/sase-visual/runs/6c68687378be4028adca1d55c5ec764f`
in workspace `sase_32`; report summary and expected/actual/diff images retained
there). Pixel diffs are stable content changes, not flakes: the old and new
renders differ in text content, and the same diffs reproduce on repeat runs.

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_help_panel.py::test_help_guide_agents_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_help_panel.py::test_help_panel_keymaps_png_snapshot`

Pixel diffs are stable text-content changes (guide paragraph wording, Workflows & Agents keymap rows) that reproduce identically across runs; the committed goldens predate the source changes that rendered them stale.

## Notes

[2026-09-22T15:27:34Z · research.28.cld] Note from research.28.cld: the 'related bead:sase-16c' link on this bead was added by mistake (a bead ID collided after a push race; it was meant for sase-16b) and was removed with `sase artifact link rm`. A link-removal defect (recorded on sase-yy.8.6) leaves it rendered here anyway. Ignore it; it has no bearing on this task.

[2026-09-23T01:25:57Z · sase-169.land] LIKELY RESOLVED: commit 4be75a3d4 (sase-169.5) regenerated help_guide_agents_120x40.png; help_keymaps_changespecs_120x40.png is also unchanged against the current source. Evidence from sase-169.land at master 4be75a3d4 (workspace sase_16): targeted 'just fix-tui-screenshots --check' over the family_panel_gate, retry_e2e, axe, axe_descriptions, axe_layout, axe_runs, help_panel, launch_context_bar, and link_rail visual files was check clean (46 passed; created=0 updated=0 unchanged=45; run a328c3a1b342458abcb240ee525d363a). Both goldens this bead names were in that run and were unchanged.

[2026-09-25T12:31:00Z · sase-17x.13.land] Status check by sase-17x.13.land at master ea130c678 (2026-09-25): a full just test-visual run no longer reports help_keymaps_changespecs_120x40 drift. help_guide_agents_120x40 still drifts, but only its scrollbar thumb (the guide grew): the only change to its source (src/sase/ace/tui/widgets/agent_onboarding.py) since the golden's last update (d9f3cbd4c) is bde335de5 (sase-17x.13.4), which added the ':' Command Line row. The sase-17x.13 follow-up plan regenerates help_guide_agents with the other Command Line-caused goldens; after it lands this bead may have nothing left.

[2026-09-26T00:55:03Z · sase-17x.13.10.land] Help drift is gone at master 7cb835953 (checked by the sase-17x.13.10 land agent). help_guide_agents_120x40 was regenerated by 9518b31df (sase-17x.13.10.6) and help_keymaps_changespecs_120x40 is current. The full test_ace_png_snapshots_help_panel.py file passed check mode with no drift, and neither golden appears in a full just test-visual drift list.

## Lineage

```mermaid
flowchart TD
    n0["sase-16a: Stale help PNG goldens: guide_agents and keymaps_changespecs drifted before operator-search work [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0pp--code][1] | Judge whether stale help golden report duplicates my visual drift finding | 1 |
| read-by | [agent:research.28.cld][2] | Recheck mistaken link removal after reverse-order rm | 5 |
| read-by | [agent:sase-17x.13.10.land][3] | Confirm close status after landing close | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0pp.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.28.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17x.13.10.land/README.md

<!-- sase:referenced-by:end -->
