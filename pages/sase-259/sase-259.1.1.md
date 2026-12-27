# Bead: sase-259.1.1 — Copy panel on the shared gate modal

[Bead Pages](../README.md) / [sase-259.1](sase-259.1.md) / sase-259.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-259.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-259.plan.md) · **Assignee:** `sase-259.1.1` · **Size:** medium
**Created:** 2026-12-26 18:09:53 EST · **Closed:** 2026-12-26 21:19:40 EST
**Plan:** [202612/gate\_copy\_panel.md](https://github.com/sase-org/sase--plans/blob/main/202612/gate_copy_panel.md)

## Description

panel: Share the question copy seam, then give the six kinds that use CustomGateModal a safe priority y key, a clickable cue and a copy panel.

## Notes

[2026-12-27T02:19:21Z · sase-259.1.1] PROPOSED FOLLOW-UP: symvision gives misleading errors when the linked sase-bob checkout is absent — in a workspace where sase/repos/linked/sase-bob was never opened, `just _lint-symvision` says the external repository "does not reference symbol" for 6 pragmas (host_completion.py, bead_binding.py, approved_launch.py) and hides real findings. Running `sase repo open sase-bob` fixed it. The lint should open the checkout or say it is missing.

[2026-12-27T02:19:29Z · sase-259.1.1] For later phases: shared copy progress, blocking, ordered delivery and panel opening are in modals/copy_panel_mixin.py (CopyPanelMixin; override _copy_blocked for a focused text box). Pure rows, keys and cue are in gate_copy_items.py, the y binding and check_action guard in gate_copying.py, and the panel in gate_copy_modal.py (GateCopyModal). Test fixtures: tests/ace/tui/_gate_copy_helpers.py.

[2026-12-27T02:19:40Z · sase-259.1.1] Added the y copy panel to CustomGateModal (all six kinds that use it), a clickable cue, and one copy mixin shared with the question form. Verified: sase tool run check 0d1559b4f3fa exited 0 on the final code (all lint stages, docs build, full-suite escalation). New tests cover: screenshot gate y 3 copies the command byte for byte; slow and queued y 1 / y Enter copy and never submit; bare 1 still submits; key and click copies keep decision, toggle, note and scroll; action asking for y moves; keymap y wins; % copy mode; p after edit and blocked for cut, unreadable and invalid files; detector failure still opens the gate. Existing question test assertions unchanged. 11 gate images changed only in the footer, 2 added; visual check clean in local time and TZ=UTC.

## Dependencies

- **Blocks:** [sase-259.1.2](sase-259.1.2.md) ◐ · ⧖ 2026-12-26
- **Blocks:** [sase-259.1.4](sase-259.1.4.md) ◐ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-259.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.1/README.md) | [sase-259.1.1](sase-259.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3b70fd4`](https://github.com/sase-org/sase/commit/3b70fd403637be19adc36f9a526a140899799e55) | feat(tui): copy exact text from a gate with y | [sase-259.1.1](sase-259.1.1.md) | 2026-12-26 23:19:41 EST |
