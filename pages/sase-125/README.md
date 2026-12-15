# Bead: sase-125 — test\_action\_reset\_unconfigured\_warns\_and\_skips fails under the full parallel lane, passes in isolation

[Bead Pages](../README.md) / sase-125

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-zr.7.1.1.2` · **Size:** large
**Created:** 2026-09-17 13:19:42 EDT · **Closed:** 2026-10-26 13:57:50 EDT

## Description

Single-occurrence xdist-lane flake in the models panel edit/reset suite, same file and failure shape as sibling sase-x2.

---

\## Flake report

- **Test:** `tests/test_models_panel_edit_reset.py::test_action_reset_unconfigured_warns_and_skips`
- **Repro:** `.venv/bin/python -m pytest -q tests/test_models_panel_edit_reset.py::test_action_reset_unconfigured_warns_and_skips`

Failed once under the full parallel lane (just test-scoped escalated to the full suite because this turn's changes touched Justfile/pyproject.toml, invoked as .venv/bin/python -m pytest -n 7 --dist=worksteal -m 'not slow and not visual'): textual.widgets._option_list.OptionDoesNotExist: There is no option with an ID of 'medium', raised from tests/_models_panel_helpers.py:291 highlight_row -> panel._set_highlighted_index(option_list, option_list.get_option_index(row_id)) after ModelsPanelTestApp().run_test()/push_screen(panel)/pilot.pause(). Reran the same node in isolation 3/3 times immediately after and it passed each time (7.03s, 8.22s, 7.02s), consistent with option-list population/highlight timing racing under xdist contention rather than a deterministic defect. Discovered while running the mandatory just check/test-scoped gate during an unrelated rebase-conflict repair in sase_11 (Justfile/pyproject.toml/sase-core-revision.txt conflict); this turn's diff does not touch ModelsPanel, OptionList, or tests/_models_panel_helpers.py.

## Notes

[2026-09-17T17:21:27Z · sase-zr.7.1.1.2] RELATED: sase-ct — retired historical umbrella for the ACE TUI full-parallel/xdist flake class; its close reason forbids +1 and directs exactly this route (a narrow node-named task). RELATED: sase-x2 — sibling models-panel node in the same test file (test_models_panel_edit_reset.py) failing under the same full-parallel lane shape. (artifact link add is currently blocked: 'plans: hidden clone has uncommitted or untracked changes' from an unrelated concurrent process touching /home/bryan/.sase/projects/gh_sase-org__sase/repos/plans; recording the relation here instead.)

[2026-10-26T17:57:50Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): DUPLICATE of sase-x1. Same file as sase-x2; captured OptionDoesNotExist 'medium' from highlight_row right after pilot.pause() (tests/test_models_panel_edit_reset.py:31-32) - identical snapshot-worker race and fix as sase-x1.

## Lineage

```mermaid
flowchart TD
    n0["sase-125: test_action_reset_unconfigured_warns_and_skips fails under the full parallel lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.6.land--3][1] | Verify newer phase evidence and absorbed node aliases before closing dormant flake reports | 1 |
| read-by | [agent:sase-1sb.2.1.land--3][2] | Compare its known models-panel xdist failure with the newly reproduced OptionDoesNotExist failure. | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1sb.2.1.land.md

<!-- sase:referenced-by:end -->
