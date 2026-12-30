# Bead: sase-260.1.7 — Add athena's projects to chezmoi and update the glossary

[Bead Pages](../README.md) / [sase-260.1](sase-260.1.md) / sase-260.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-260--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-260.md) · **Assignee:** `sase-260.1.7` · **Size:** small
**Created:** 2026-12-27 15:46:19 EST · **Closed:** 2026-12-30 05:41:12 EST
**Plan:** [202612/configured\_projects.md](https://github.com/sase-org/sase--plans/blob/main/202612/configured_projects.md)

## Description

rollout: check compatibility, add athena's projects to the shared chezmoi config and apply the approved glossary decision.

## Notes

[2026-12-29T19:06:44Z · dev-3w.1.3] From dev-3w.1.3 (prepare phase of dev-3w.1, moving the seven SASE area repos from bbugyi200 to bugyi-life): please leave the seven area projects (body, cash, dev, fleet, gtd, job, love) out of projects: in chezmoi's home/dot_config/sase/sase.yml for now. Listing them under bbugyi200 would block +<area> launches once clones switch to bugyi-life; dev-3w.1 will add them under gh:bugyi-life/<area> once switched (verify adds the first six; dev's switch adds dev). Also note that dev-3w.1.3 is adding bugyi-life to github_orgs in home/dot_config/sase/sase.yml.

[2026-12-30T10:18:47Z · sase-260.1.7] Rollout verified: reconciled `sase project list -s all --json` on athena (16 projects). Added the 7 non-area enabled projects (`actstat`, `bob-cli`, `roost`, `sase`, `sase-bob`, `sase-spotify` with alias `spotify`, `snipstop`) to `projects:` in chezmoi `home/dot_config/sase/sase.yml`. Left out `tailnet-old` and `bob-sase` per `retired_projects = leave_out`, and left out the 7 area projects (`body`, `cash`, `dev`, `fleet`, `gtd`, `job`, `love`) per Note #1 from dev-3w.1.3 so dev-3w.1 can add them under `gh:bugyi-life/<area>` once migrated. Updated `glossary:sase-project` and `glossary:project-tag` per `glossary_notes = yes` and republished via `sase memory init` and `just fix` (updating generated `docs/reference/glossary.md`). Verified: (1) previous SASE runtimes (`v0.20.0` and `296a8cf101~1`) tolerate `projects:` cleanly (`config.layers` OK, `project list -j` empty); (2) isolated new code shows exact 7 `not-set-up` entries, empty default `list -j`, alias `spotify` resolution, healthy `project.configured` doctor, and clean merge with `sase_athena.yml`, `sase_apollo.yml`, and `sase_hypnos.yml`; (3) athena simulation against copies of `~/.sase/projects/*.sase` reports 7 ready / 0 not-set-up / doctor OK; (4) local bare-git fixture verified `setup_configured_project` with zero remote writes plus CLI `sase project add`, alias-preserving repeat `add`, and idempotent `Plan: current` offline with no GitHub credentials or real agent; (5) chezmoi `just lint-keep-sorted`, `just fmt-check`, `just lint-py`, `just lint-md`, `sase_completion_test.sh`, `xfile`/`reclaim` pytest, and schema validation passed; (6) sase lint gates, refreshed `just _lint-symvision`, `just docs-lint`, `just validate`, `just validate-committed-plans`, `just docs-check`, and 54 targeted configured-project/glossary pytest tests passed.

[2026-12-30T10:18:57Z · sase-260.1.7] PROPOSED FOLLOW-UP: Pre-existing clean-base failure in tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget — measured 11,378,667 normalized source bytes against the 11,366,949 cap on base 2432ea3cb2 (already recorded on parent epic sase-260.1 Note #3 and sase-27k.1); unaffected by this markdown/config-only phase.

[2026-12-30T10:38:41Z · sase-260.1.7--1] Monitored `just check` (d4207d99962b2b370e0fc320f3b392bb) passed cleanly (exit 0, verdict: pass, KNOWN 0 / FLAKY 0). Prepared host completion fell back solely due to `no_new_incomplete_coverage:chezmoi` from `accept: no-new`; submitting final declaration directly to commit both repositories and close sase-260.1.7.

[2026-12-30T10:41:12Z · sase-260.1.7--1] Closed by explicit `sase stitch create -B close` after create_commit landed 0e9b1b082e ("docs(glossary): document configured projects in Sase Project and Project Tag"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-260.1.7` if more work remains.

## Dependencies

- **Depends on:** [sase-260.1.5](sase-260.1.5.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [sase-260.1.6](sase-260.1.6.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-260.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-260.1.7.md) | [sase-260.1.7](sase-260.1.7.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0e9b1b0`](https://github.com/sase-org/sase/commit/0e9b1b082e3bd3fe61b36f0e975db5ae450f17e4) | docs(glossary): document configured projects in Sase Project and Project Tag | [sase-260.1.7](sase-260.1.7.md) | 2026-12-30 05:40:20 EST |
| chezmoi | [`chezmoi@a82faf2`](https://github.com/bbugyi200/dotfiles/commit/a82faf22eacf0a51c0fef46fd8b8dbed86f6ee08) | feat(sase): add athena's configured projects to shared sase.yml | [sase-260.1.7](sase-260.1.7.md) | 2026-12-30 05:41:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-260.1.7--1][1] | Check bead state and notes after monitor completed | 1 |
| read-by | [agent:sase-26s.1.land][2] | Landing sase-26s.1: is the red TUI import budget already recorded | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-260.1.7.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md

<!-- sase:referenced-by:end -->
