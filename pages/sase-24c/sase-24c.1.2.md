# Bead: sase-24c.1.2 — Add note from an Agents-tab row

[Bead Pages](../README.md) / [sase-24c.1](sase-24c.1.md) / sase-24c.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-24c.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-24c.plan.md) · **Assignee:** `sase-24c.1.2` · **Size:** medium
**Created:** 2026-12-23 19:43:08 EST · **Closed:** 2026-12-24 01:49:50 EST
**Plan:** [202612/agents\_tab\_bead\_notes.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_bead_notes.md)

## Description

keys: carry the assigned bead on every agent row (sase-core and sase), choose the right bead for each kind of row, and add the key, footer, help, palette and docs.

## Notes

[2026-12-24T06:49:27Z · sase-24c.1.2] For the proof phase: the leader key n is handled in _leader_mode.py and calls add_note_to_selected_row in src/sase/ace/tui/actions/agents/_bead_note.py. bead_for_row in src/sase/ace/tui/models/row_bead.py picks the bead; the footer, the palette and the key all go through it. tests/ace/tui/test_agents_bead_note_key.py mounts Agents rows with patch_startup_loaders and presses the key. I refreshed the two help screenshots; the dialog over the Agents tab and the footer hint still need theirs. A clan with agents on several machines uses only its local agents, but the palette hides the command there when all its remote agents share one machine, because that clan row counts as remote.

[2026-12-24T06:49:34Z · sase-24c.1.2] PROPOSED FOLLOW-UP: test_agents_metadata_search_typing_and_committed_png_snapshots can capture a loading state — under a 12-worker visual run the search froze its text while MEMORY, GLOSSARY and SKILLS still said resolving, and just fix-tui-screenshots wrote that as the new image. The committed images matched on 3 of 3 reruns of the same tree, so I restored them. The test should wait for those lanes before it presses the search key.

[2026-12-24T06:49:41Z · sase-24c.1.2] PROPOSED FOLLOW-UP: just check fails its symvision stage in a workspace where sase-bob is not open — it falls back to an out-of-date cached clone and reports 5 pragmas in bead_binding.py and approved_launch.py. Opening sase-bob with sase repo open fixes it. This is probably another case of sase-20b (cached external clones are never refreshed).

[2026-12-24T06:49:50Z · sase-24c.1.2] Carried bead_id on the compact agent row (sase-core and sase), added the row-to-bead rule for every row kind in the plan, and added the leader key n with its footer hint, help, palette entry, Archive and remote guards, and docs. Implemented leader_n, archived_rows = no and remote_rows = no. Verified on current master: sase tool run check succeeded in sase (run 75f327b5028cf59946a321d9801111fe) and in sase-core (run ec08ec7643e91c818a7af94a48b532e8), and the help, Archive, palette and Add note screenshots match. Not done here: a real monitor stopped from the Agents tab, which is the proof phase.

## Dependencies

- **Depends on:** [sase-24c.1.1](sase-24c.1.1.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [sase-24c.1.4](sase-24c.1.4.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-24c.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.2/README.md) | [sase-24c.1.2](sase-24c.1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@1f8ebda`](https://github.com/sase-org/sase-core/commit/1f8ebdabce0ed270e6601507d9914885ea2d881d) | feat(agent-scan): carry the assigned bead on compact rows | [sase-24c.1.2](sase-24c.1.2.md) | 2026-12-24 01:51:03 EST |
| sase | [`f36370b`](https://github.com/sase-org/sase/commit/f36370b4f32eafe97a84b30e520ce5ec070d823e) | feat(ace): add a bead note from an Agents-tab row | [sase-24c.1.2](sase-24c.1.2.md) | 2026-12-24 01:52:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24c.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-24c.1.3][2] | Need sibling phase status | 1 |
| read-by | [agent:sase-24c.1.4][3] | Context for phase proof sase-24c.1.4 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.4/README.md

<!-- sase:referenced-by:end -->
