# Bead: sase-260.1 — Configured projects that set themselves up on first launch

[Bead Pages](../README.md) / [sase-260](README.md) / sase-260.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-260--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-260.md) · **Assignee:** `sase-260.1.land`
**Created:** 2026-12-27 15:46:01 EST
**Plan:** [202612/configured\_projects.md](https://github.com/sase-org/sase--plans/blob/main/202612/configured_projects.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/configured_projects.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/configured_projects.md

<!-- sase:links:end -->

## Description

On any machine with the user's SASE config, the first `+foo` launch clones and registers the configured project, then starts the agent. Every project in use on athena is in the chezmoi config.

## Notes

[2026-12-29T02:37:22Z · sase-26s.1.4--5] DISCOVERED ISSUE: tests/project_onboarding/test_configured.py (added in 296a8cf101 / sase-260.1.2) fails 5/8 tests (test_layers_and_repo_provenance, test_missing_catalog_cli_and_refresh, test_conflict_invalid_and_skipped_aliases, test_bare_git_remains_explicit_and_fields_override, test_project_config_cannot_redirect_parse_probe_or_checkout) in reused workspace venvs whose installed sase-github is 0.2.6. sase/sase.yml requires sase-github>=0.2.5 so tools/setup_required_plugins ('uv pip install --no-deps sase-github>=0.2.5' without --upgrade) no-ops, yet sase-github 0.2.6 predates ws_parse_repo_ref so workspace_provider.parse_repo_ref('gh', 'org/code') returns None. Unlike the other tests/project_onboarding/test_*.py files, test_configured.py invokes live parse_repo_ref('gh', ...) without mocking it. Observed in ToolRun f8ddc625a1f6c2bd7b06cd7d7afc242a (monitor ttdce61mnxzc) on master 14c543784c; upgrading .venv sase-github 0.2.6->0.2.26 immediately passed all 8 tests (8 passed in 4.13s).

[2026-12-29T02:43:05Z · sase-252.1.8.1.land] DISCOVERED ISSUE: More evidence for note 1 (test_configured.py needs a newer sase-github than the declared floor). Three phases of sase-252.1.8.1 saw the same five failures with sase-github 0.2.11, 0.2.12 and 0.2.16, also on a clean 3a56633733. All eight tests passed with 0.2.26. So the floor in sase/sase.yml has to be above 0.2.16. I did not look for the first version that has ws_parse_repo_ref. Reported by sase-252.1.8.1.2 (note 4), .3 (notes 1 and 3) and .4 (note 2).

[2026-12-29T14:32:46Z · sase-26z--code] DISCOVERED ISSUE: tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails on clean master b47cc1db1e: 11,368,981 normalized source bytes against the 11,366,949 cap. It is a fixed byte count, so it fails on every run. `tools/tui_import_closure --diff 161b54a88c` attributes +9,634 bytes since the cap was last set; the largest contributor is sase.agent.launch_configured (+8,127, added to the startup closure by dbf9868f53 / sase-260.1.4). Startup modules import launch_project_scope from it at module level, for example launch_cwd_agents.py:8 and launch_cwd_bead_work.py:11. Moving that small context manager to a light module should defer the rest. Seen in ToolRun cb4476c2f5171af290063b96371dffec.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-260.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.land/README.md) | [sase-260.1](sase-260.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26s.1.land][1] | Landing sase-26s.1: is the red TUI import budget or the test_configured failure already recorded here | 1 |
| read-by | [agent:sase-26z--code][2] | Find the active epic that owns dbf9868f53, which pushed the TUI import footprint over its cap | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26z.md

<!-- sase:referenced-by:end -->
