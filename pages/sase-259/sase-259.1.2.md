# Bead: sase-259.1.2 — Copy keys on sudo, launch and HITL gates

[Bead Pages](../README.md) / [sase-259.1](sase-259.1.md) / sase-259.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-259.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-259.plan.md) · **Assignee:** `sase-259.1.2` · **Size:** small
**Created:** 2026-12-26 18:09:54 EST · **Closed:** 2026-12-27 00:58:21 EST
**Plan:** [202612/gate\_copy\_panel.md](https://github.com/sase-org/sase--plans/blob/main/202612/gate_copy_panel.md)

## Description

other-gates: Add a full-command panel to sudo, direct copy to launch and HITL, and a test that makes every registered gate kind choose its copy behavior.

## Notes

[2026-12-27T05:58:00Z · sase-259.1.2] PROPOSED FOLLOW-UP: Enter on the sudo review modal toggles the highlighted command instead of running — the footer and docs/reference/automation/sudo.md say Enter is "authenticate & run", but the focused SelectionList inherits an Enter binding from OptionList and takes the key first. Probed on the unchanged modal in a headless app: Enter returned no result and deselected the first command, so a later run would silently skip it. Predates this epic (sudo_request_modal.py BINDINGS). Fix by making Enter a priority binding that stands aside in the feedback box, or correct the hint and docs.

[2026-12-27T05:58:07Z · sase-259.1.2] PROPOSED FOLLOW-UP: copy-panel row previews can misread long commands that start with an absolute path — truncate_preview_text in question_copy_items.py cuts values starting with "/" or "~/" in the middle, so "/usr/bin/bash -c ... /usr/bin/apt-get update" shows as "/usr/…/usr/bin/apt-get update". The sudo panel cuts only the end for this reason (sudo_copy_items.py); question snippets and values found in gate notes still use the middle cut. Only the row text is affected, never the copied value. Limiting the middle cut to values without spaces would fix it.

[2026-12-27T05:58:14Z · sase-259.1.2] PROPOSED FOLLOW-UP: docs/reference/tui/agent-workflows.md still says the question modal uses y to copy questions and selected answers — y now opens the copy panel, and y y copies them.

[2026-12-27T05:58:21Z · sase-259.1.2] Sudo: priority y opens a panel with one complete shlex-joined command per row, labeled by reviewed id, starting on the first uncopied one, with a line saying it leaves out directory, environment and user. Launch: y copies the exact preview file; missing, unreadable, empty or invalid UTF-8 previews warn and copy nothing (invalid UTF-8 used to raise while opening). HITL: y copies the Output text without attached files. All three footers show the key. The copy-blocked check_action guard moved into CopyPanelMixin. tests/ace/tui/test_gate_kind_copy_keys.py maps every registered gate kind, so a new kind fails until someone chooses. Verified: sase tool run check ca2f2deb5fe3 exited 0 on the final code. Tests cover the long quoted command, queued y Enter, unchanged selection, y typed in the feedback box, percent copy mode on all three, bad launch previews, and plan y/Y (existing key-press test plus the table). Docs updated in notifications-modal, agent-workflows and sudo. Sudo images: 2 changed only in the footer, 1 added; all inspected, and the snapshot check is clean in local time and TZ=UTC.

## Dependencies

- **Depends on:** [sase-259.1.1](sase-259.1.1.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-259.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.2/README.md) | [sase-259.1.2](sase-259.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d33a777`](https://github.com/sase-org/sase/commit/d33a7771261bcd2b2ba04f1af78549df4ca1392e) | feat(tui): add a y copy key to sudo, launch and HITL gates | [sase-259.1.2](sase-259.1.2.md) | 2026-12-27 01:00:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-259.1.2][1] | Check notes before closing | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.2/README.md

<!-- sase:referenced-by:end -->
