# Bead: sase-260.1 — Configured projects that set themselves up on first launch

[Bead Pages](../README.md) / [sase-260](README.md) / sase-260.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-260--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-260.md) · **Assignee:** `sase-260.1.land`
**Created:** 2026-12-27 15:46:01 EST · **Closed:** 2026-12-30 16:27:46 EST
**Plan:** [202612/configured\_projects.md](https://github.com/sase-org/sase--plans/blob/main/202612/configured_projects.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/configured_projects.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-28z][2] | sase-260.1 added configured projects and left the sase-bob dispatcher out of scope |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/configured_projects.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-28z/README.md

<!-- sase:links:end -->

## Description

On any machine with the user's SASE config, the first `+foo` launch clones and registers the configured project, then starts the agent. Every project in use on athena is in the chezmoi config.

## Notes

[2026-12-29T02:37:22Z · sase-26s.1.4--5] DISCOVERED ISSUE: tests/project_onboarding/test_configured.py (added in 296a8cf101 / sase-260.1.2) fails 5/8 tests (test_layers_and_repo_provenance, test_missing_catalog_cli_and_refresh, test_conflict_invalid_and_skipped_aliases, test_bare_git_remains_explicit_and_fields_override, test_project_config_cannot_redirect_parse_probe_or_checkout) in reused workspace venvs whose installed sase-github is 0.2.6. sase/sase.yml requires sase-github>=0.2.5 so tools/setup_required_plugins ('uv pip install --no-deps sase-github>=0.2.5' without --upgrade) no-ops, yet sase-github 0.2.6 predates ws_parse_repo_ref so workspace_provider.parse_repo_ref('gh', 'org/code') returns None. Unlike the other tests/project_onboarding/test_*.py files, test_configured.py invokes live parse_repo_ref('gh', ...) without mocking it. Observed in ToolRun f8ddc625a1f6c2bd7b06cd7d7afc242a (monitor ttdce61mnxzc) on master 14c543784c; upgrading .venv sase-github 0.2.6->0.2.26 immediately passed all 8 tests (8 passed in 4.13s).

[2026-12-29T02:43:05Z · sase-252.1.8.1.land] DISCOVERED ISSUE: More evidence for note 1 (test_configured.py needs a newer sase-github than the declared floor). Three phases of sase-252.1.8.1 saw the same five failures with sase-github 0.2.11, 0.2.12 and 0.2.16, also on a clean 3a56633733. All eight tests passed with 0.2.26. So the floor in sase/sase.yml has to be above 0.2.16. I did not look for the first version that has ws_parse_repo_ref. Reported by sase-252.1.8.1.2 (note 4), .3 (notes 1 and 3) and .4 (note 2).

[2026-12-29T14:32:46Z · sase-26z--code] DISCOVERED ISSUE: tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails on clean master b47cc1db1e: 11,368,981 normalized source bytes against the 11,366,949 cap. It is a fixed byte count, so it fails on every run. `tools/tui_import_closure --diff 161b54a88c` attributes +9,634 bytes since the cap was last set; the largest contributor is sase.agent.launch_configured (+8,127, added to the startup closure by dbf9868f53 / sase-260.1.4). Startup modules import launch_project_scope from it at module level, for example launch_cwd_agents.py:8 and launch_cwd_bead_work.py:11. Moving that small context manager to a light module should defer the rest. Seen in ToolRun cb4476c2f5171af290063b96371dffec.

[2026-12-30T21:27:46Z · sase-260.1.land] VERIFIED on master 76796ea71f plus this lander's edits. All 7 phases are closed and real in the code, and both reviewer decisions are honored: tailnet-old and bob-sase are left out, and only the two approved glossary strands changed. No epic symbols. The one NO COMMIT note (sase-260.1.4 note 2, unexplained) was a crashed run; its work landed in dbf9868f53.

END TO END, with real `sase run` processes on an isolated machine and the fake provider: a first +fleet launch cloned, registered and ran in the project's own workspace; +net reused it without setup; a typed %if prompt set up its project first; a batch with one broken project exited 1 and started no agent. Setup alone left the source repository unchanged. A later bare Git launch still pushes its usual "Initialize SDD" commit, which is older behavior. Launches from the TUI are covered by tests, not by this run.

LIVE: project.configured is OK on athena, apollo and hypnos, with 14 configured and 0, 5 and 4 not set up. athena has no footer and still lists 14 enabled projects. The seven areas are listed under bugyi-life, added by dev-3w.1 and dev's switch. The config was already applied on athena, so I did not run chezmoi update.

FIXED IN THIS LANDING
- Notes 1 and 2: the sase-github floor is now >=0.2.24. The ref parser arrived in 0.2.23 (0.2.22 fails the five tests, 0.2.23 passes) and refs keep their host from 0.2.24.
- Note 3: the import budget was fixed on master by 76f363709a, then exceeded again by later commits. memory_project_chip.py no longer loads sase.project_tags at startup: 11,349,768 bytes against the 11,366,949 cap.
- Integration: `sase memory read -p` and `sase artifact read -p`, added while this epic ran, now say that a configured project is not set up and name the command.

CHECKS: every stage of just check was run, but split into parallel jobs instead of one just check run. All 20 lint, docs and validation gates pass. The full suite on 8d5b4c355c had 4 failures in 74,486 tests: the import budget (fixed above), two worker pool tests caused by my environment overrides, and test_subprocess_utf8_decode, which passed alone. After the fix the 1,943 scoped test files passed. After moving to 76796ea71f I reran the gates and about 1,090 related tests, not the whole suite.

FOLLOW-UPS
- .1 note 2 (finished tool run recorded as lost): filed sase-290.
- .2 note 1 (onboarding tests call gh): filed sase-291.
- .2 note 2 and .6 note 1 (Symvision without a sase-bob checkout): +1 on sase-20b.
- .2 note 3 (queued_model_alias path audit): declined, the audit passes now.
- .4 note 4 and .7 note 3 (import budget): declined as tasks, fixed here.
- .5 note 1 (release-cut temp directories): declined, sase-275 tracks it and 3c5182b094 fixed it.
- The plan's sase-bob dispatcher follow-up: filed sase-28z.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-260.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.land/README.md) | [sase-260.1](sase-260.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c2c000c`](https://github.com/sase-org/sase/commit/c2c000cc61f2a6a8969fa3795cb80a9d7da6f1a2) | fix(project): require a sase-github that parses refs and name projects not set up | [sase-260.1](sase-260.1.md) | 2026-12-30 16:31:24 EST |
| sase--plans | [`sase--plans@bc66a0f`](https://github.com/sase-org/sase--plans/commit/bc66a0fafe4b2b02345c3e479d9fb8ae961e2fbf) | docs(plans): mark the configured projects plan done | [sase-260.1](sase-260.1.md) | 2026-12-30 16:32:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26s.1.land][1] | Landing sase-26s.1: is the red TUI import budget or the test_configured failure already recorded here | 1 |
| read-by | [agent:sase-26z--code][2] | Find the active epic that owns dbf9868f53, which pushed the TUI import footprint over its cap | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26z.md

<!-- sase:referenced-by:end -->
