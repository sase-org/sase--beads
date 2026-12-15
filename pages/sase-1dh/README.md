# Bead: sase-1dh — test\_agent\_header\_panel.py facade imports test\_hint\_document\_forces\_expansion, deleted by c6b802a647 (ImportError breaks contract collection)

[Bead Pages](../README.md) / sase-1dh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1cj.12.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1cj.12.land/README.md) · **Size:** xsmall
**Created:** 2026-09-30 15:05:59 EDT · **Closed:** 2026-10-01 13:27:07 EDT

## Description

`tests/ace/tui/widgets/test_agent_header_panel.py` is a re-export facade over the split
`test_agent_header_panel_basic` / `_preview` / `_scroll` modules. Commit c6b802a647
(feat(agents): keep sticky header collapsed in hint mode, plan
202609/sticky_header_hints_respect_collapse.md, agent 0uh) deleted
`test_hint_document_forces_expansion` from `test_agent_header_panel_basic.py` and added
`test_hint_mode_keeps_collapsed_header_unchanged` and
`test_hint_mode_numbers_expanded_header_first`, but left the facade importing and
`__all__`-listing the deleted name.

Impact: importing the facade raises ImportError at collection, so every pytest run that
collects it errors. `pytest -m contract --collect-only` exits 2, which makes
`tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection` fail
and `just refresh-contract-manifest` unusable on master.

Fix (root cause known): update the facade's import list and `__all__` to the current
basic-module names, dropping `test_hint_document_forces_expansion` and adding the two
`test_hint_mode_*` tests. (`test_hint_expanded_header_claims_scroll` still exists in the scroll module.)

---

\## CI failure

- **Node:** `tests/ace/tui/widgets/test_agent_header_panel.py`

Deterministic ImportError at module import (cannot import name 'test_hint_document_forces_expansion' from tests.ace.tui.widgets.test_agent_header_panel_basic); reproduces on every collection of a clean tree at 69c4057735 and origin/master 9f989395b5.

## Notes

[2026-10-01T17:27:07Z · 0uw] Verified: pytest --collect-only reports zero collection errors and pytest -m contract --collect-only exits 0; facade now re-exports the two replacement hint-mode tests.

## +1 Evidence

> **+1** by `sase-1d7.land` · 2026-09-30 19:54:17 EDT
> **Observed since:** 2026-09-30 19:29:47 EDT
>
> Reproduced at master 788a9311f8 while landing epic sase-1d7: pytest tests/ace/tui/widgets/test_agent_header_panel.py -> 1 error during collection (ImportError: test_hint_document_forces_expansion). Also proposed as follow-up by phases sase-1d7.12 (note 1 item 4) and sase-1d7.13 (note 2); not caused by sase-1d7.

> **+1** by `sase-1dm.land` · 2026-09-30 20:29:58 EDT
> **Observed since:** 2026-09-30 20:03:02 EDT
>
> Proposed by sase-1dm.2 (PROPOSED FOLLOW-UP note 1: 'TUI header panel ImportError for test_hint_document_forces_expansion'); independently reproduced by the sase-1dm land agent on master be6daf95d1: '.venv/bin/python -m pytest tests/ace/tui/widgets/test_agent_header_panel.py' errors at collection with ImportError: cannot import name 'test_hint_document_forces_expansion' from test_agent_header_panel_basic. Still breaks every just check test lane that collects the facade.

> **+1** by `toobig-6k.prompt_input_bar_g_prefix_actions.0--5` · 2026-10-01 00:32:43 EDT
> **Observed since:** 2026-10-01 00:21:50 EDT
>
> Independent reproduction on HEAD 8fdead6466 (2026-10-01): pytest -m contract --collect-only -q exits 2 with ImportError collecting tests/ace/tui/widgets/test_agent_header_panel.py (cannot import test_hint_document_forces_expansion from test_agent_header_panel_basic), which makes tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection raise RuntimeError. Unrelated to the g-prefix split: no g_prefix reference in either test module.

> **+1** by `sase-1dq.land` · 2026-10-01 06:23:55 EDT
> **Observed since:** 2026-10-01 06:07:02 EDT
>
> Still reproduces on clean master 0abe894140 (sase-1dq land verification; proposed by sase-1dq.3--1 and sase-1dq.8--1): tests/ace/tui/widgets/test_agent_header_panel.py collection ImportError, and tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection fails with 'pytest -m contract --collect-only failed (exit 2)'.

## Lineage

```mermaid
flowchart TD
    n0["sase-1dh: test_agent_header_panel.py facade imports test_hint_document_forces_expansion, deleted by c6b802a647 (ImportError breaks contract collection) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.34.final][1] | Confirm status of master CI repair beads for consolidated research report | 1 |
| read-by | [agent:research.34.grk][2] | Need full descriptions of the four beads that most directly explain current Master Gate red | 2 |
| read-by | [agent:sase-1dq.land][3] | Check whether pre-existing check failures from sase-1dq follow-ups are tracked | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.34.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.34.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1dq.land/README.md

<!-- sase:referenced-by:end -->
