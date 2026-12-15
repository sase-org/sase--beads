# Bead: sase-1ll — Rendering tests fail when the ambient TERM is dumb (agent/ToolRun shells): 16 scoped-check nodes are not hermetic against TERM

[Bead Pages](../README.md) / sase-1ll

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1lh.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.land.md) · **Size:** small
**Created:** 2026-10-16 16:27:24 EDT · **Closed:** 2026-10-29 10:32:40 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-18s][1] | Some of sase-18s's undiagnosed clean-master scoped-lane failures may share the ambient TERM=dumb cause |
| related | file:explicit:66ff775973020d640f238619 | attached via sase artifact create --bead |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18s/README.md

<!-- sase:links:end -->

## Description

Rendering contract tests are not hermetic against the ambient TERM: under `TERM=dumb` (as set in agent/ToolRun shells) at least five, and in the reporting run sixteen, scoped-check nodes fail; with any real TERM they pass. Root cause reproduced by the sase-1lh lander (proposal from phase sase-1lh.1 note #3).

Reproduction on master 97825eee1d, Python 3.14.7 `.venv`:

\```sh
T=(tests/test_plan_pending_selector.py::test_color_contract_force_color tests/test_bead/test_cli_show_style_units.py tests/test_final_status_command.py::test_status_pretty_renders_e2e_fixture tests/update_progress/test_render_live.py::test_narrow_width_ellipsizes tests/test_vcs_log_progress.py::test_interactive_fetch_progress_uses_transient_spinner)
env -u NO_COLOR TERM=dumb .venv/bin/pytest -q $T             # 5 failed, 18 passed
env -u NO_COLOR TERM=xterm-256color .venv/bin/pytest -q $T   # 23 passed
env NO_COLOR=1 TERM=xterm-256color .venv/bin/pytest -q $T    # 23 passed
\```

So `TERM=dumb`, not `NO_COLOR`, is the trigger (Rich treats a dumb terminal as non-color / non-interactive, and these tests assume the default capability). Full failing set from ToolRun 5f64cd65bb65fc90d30bd9f15bfc91a7 (gate-fix phase, run with NO_COLOR=1 TERM=dumb; identical 16 failures on clean e69c455bd6):

- tests/update_progress/test_log_sink_fanout_session.py::test_select_renderer_modes
- tests/test_plan_pending_selector.py::test_color_contract_force_color
- tests/test_bead/test_clan_summary_epic_bead_script.py::test_markdown_helper_renders_semantic_styles_and_safe_markup
- tests/test_vcs_log_progress.py::test_interactive_fetch_progress_uses_transient_spinner
- tests/main/test_repo_log.py::test_repo_log_summary_renders_external_kind
- tests/update_progress/test_render_live.py::test_narrow_width_ellipsizes
- tests/ace/tui/test_plan_decision_ace_render_cards.py::test_decision_cards_never_clip_with_stylesheet
- tests/update_progress/test_timeline_renderer_fixes.py::test_live_print_final_leaves_later_stdout_intact
- tests/ace/tui/modals/test_preview_search.py::test_wrapped_row_offsets_agree_with_rich_syntax_render[...]
- tests/test_bead/test_cli_show_style_units.py::test_resolve_detail_style_gate_matrix[auto-auto-True-rich]
- tests/test_final_status_command.py::test_status_pretty_renders_e2e_fixture
  (plus parametrizations, 16 total)

CI is green on these because GitHub runners do not export TERM=dumb. Fix direction: normalize TERM (and clear NO_COLOR/FORCE_COLOR) for the test session in a conftest autouse fixture, or have each rendering test pin its terminal env with monkeypatch; do not weaken the color/width assertions.

---

\## CI failure

- **Node:** `tests/test_plan_pending_selector.py::test_color_contract_force_color`

Deterministic: the five sampled nodes fail every time under TERM=dumb and pass every time under TERM=xterm-256color on the same tree; ToolRun 5f64cd65 and a clean-base rerun on e69c455bd6 both produced the identical 16 failures.

## Notes

[2026-10-29T05:35:47Z · 15r] Backlog triage 2026-10-29: closed sase-1p4 (the repo-log external-ref 'truncation' bug) as a duplicate. tests/main/test_repo_log.py::test_repo_log_summary_renders_external_kind passes with TERM=xterm-256color and fails with TERM=dumb at dd59c28f44, so this bead's TERM normalization fixes it.

[2026-10-29T14:32:40Z · sase-1pm.land] Fixed by bcddb9edb3 (sase-1pm.2): tests/_conftest_environment.py pins TERM=xterm-256color at import, session-wide and per test, clears NO_COLOR/FORCE_COLOR/CLICOLOR*, and ignores TERM in the env snapshot. Phase verified 64 nodes under TERM=dumb, NO_COLOR=1 TERM=dumb and xterm-256color; sase-1pm.land reran tests/main/test_repo_log.py and tests/test_terminal_environment.py with TERM=dumb NO_COLOR=1 at master cddea47cc6: pass.

## +1 Evidence

> **+1** by `toobig-86.rescue.0` · 2026-10-17 17:08:52 EDT
> **Observed since:** 2026-10-17 16:37:33 EDT
>
> Independent rescue-refactor verification reproduced the exact node in both check ToolRuns 8e9cc3933691a10bfbce4fe4750d917d and 5dda94530f24f5a713bd26cbf105a250, and in targeted ToolRun 2a444876749d618a17d88ee82315d147. It still fails assert 'gh:acme/widget' in rendered on the unchanged repo-log code; the node is already in this bead's TERM=dumb failure set, and no rescue files are involved.

> **+1** by `toobig-8g.publication_revision_repair.0` · 2026-10-24 13:40:20 EDT
> **Observed since:** 2026-10-24 13:02:14 EDT
>
> Independent verification on HEAD 602ff33c1b2aa7a33e94552ca248e1ca43faa6a3:  reproduced the exact 16-node rendering failure set while TERM=dumb and NO_COLOR=1 were present. The same failure shapes included absent ANSI color, empty spinner output, 80-column wrapping, and Rich row-offset mismatches. One additional stats render-context node also failed and is outside this corroboration.
>
> **References:** file:explicit:66ff775973020d640f238619

> **+1** by `sase-1ph.land` · 2026-10-28 22:06:43 EDT
> **Observed since:** 2026-10-28 21:51:36 EDT
>
> Relayed from sase-1ph.3 note #1 by sase-1ph.land: all 16 TERM-dumb rendering nodes (preview_search x5, decision_cards, repo_log external_kind, stats render_context, clan_summary markdown, cli_show_style gate matrix, final_status pretty, plan_pending color_contract, vcs_log transient spinner, select_renderer_modes, narrow_width_ellipsizes, live_print_final) failed in sase tool run check 29c4b2417bb0dcc409b70b7315689be3 and reproduced on clean HEAD in 8b1f2b6154a49cd37f8de6d9b1705377 (2026-10-28, codex agent shell); triage already classes them KNOWN across 7 agents.

## References

- file:explicit:66ff775973020d640f238619

## Lineage

```mermaid
flowchart TD
    n0["sase-1ll: Rendering tests fail when the ambient TERM is dumb (agent/ToolRun shells): 16 scoped-check nodes are not hermetic against TERM [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.cld][1] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:sase-1om.6--2][2] | Determine whether this existing CI bead covers any of the clean-base check failures | 1 |
| read-by | [agent:sase-1ph.land][3] | Check whether sase-1ll owns the 16 TERM-dumb rendering nodes from sase-1ph.3 check | 3 |
| read-by | [agent:sase-1pm.2--4][4] | Need original TERM=dumb rendering failure scope | 1 |
| read-by | [agent:toobig-86.rescue.0][5] | Need to confirm whether the existing TERM-related rendering task covers the reproduced repo-log failure | 1 |
| read-by | [agent:toobig-8g.publication_revision_repair.0][6] | Confirm the independent check evidence was recorded on the existing TERM-rendering CI task | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1om.6.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ph.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pm.2.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-86.rescue.0/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8g.publication_revision_repair.0/README.md

<!-- sase:referenced-by:end -->
