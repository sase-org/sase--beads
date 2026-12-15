# Bead: sase-i1.4 — Finish and land opt-in regex bead search

[Bead Pages](../README.md) / [sase-i1](README.md) / sase-i1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-i1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-i1.land/README.md) · **Assignee:** `sase-i1.4.land`
**Created:** 2026-08-09 09:05:11 EDT · **Closed:** 2026-08-09 11:03:46 EDT
**Plan:** [202608/bead\_search\_regex\_landing.md](https://github.com/sase-org/sase--plans/blob/main/202608/bead_search_regex_landing.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/bead_search_regex_landing.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/bead_search_regex_landing.md

<!-- sase:links:end -->

## Description

Epic sase-i1 is complete in normal published installs and local development: regex matching works consistently in both lanes, literal search keeps its cheap substring path, the released core floor is correct, all follow-ups are routed, and the epic is closed with its linked plan marked done.

## Notes

[2026-08-09T13:13:07Z · we] DISCOVERED ISSUE: Independent reproduction while verifying an unrelated glossary-title change at a3a536a03. After just install, the focused glossary tests pass, but just check escalates to the full suite and fails in bead search because src/sase/core/bead_read_facade.py passes regex= to the Rust bead_search binding while the installed/built binding rejects it: TypeError: bead_search() got an unexpected keyword argument 'regex'. Focused rerun reproduces with .venv/bin/pytest tests/test_bead/test_cli_search.py tests/test_bead/test_cli_show_json.py::test_search_json_keeps_phase_size_in_machine_output tests/test_core_facade/test_bead_read.py::test_read_facade_matches_bead_project_queries -q -> 15 failed, 5 passed. This matches the active published-binding-floor work already described on sase-i1/sase-i1.4, so no standalone task bead was created.

[2026-08-09T13:23:52Z · wf] DISCOVERED ISSUE: Independent reproduction during unrelated prompt-glossary verification on 2026-08-09 at ~09:19 EDT. After 'just install', focused glossary tests and 'just test-visual' passed, but 'just check' escalated to the full suite and failed in bead search tests because src/sase/core/bead_read_facade.py passes regex= to bead_search while the installed local binding rejects it: TypeError: bead_search() got an unexpected keyword argument 'regex'. Focused reproduction: .venv/bin/python -m pytest tests/test_bead/test_cli_search.py::test_handle_bead_search_regex_matches_when_literal_cannot -q -vv fails with that TypeError. This matches the active published-binding-floor work on this epic; no standalone task bead created.

[2026-08-09T15:03:46Z · sase-i1.4.land] Land audit completed on main d7e9ae8ae and current core master. Showed sase-i1.4 and all four children; every child is closed done and every note was reviewed. Source and commit verification: original Python feature a3a536a03 threads -e/--regex through parser, project/read facade, Rust binding, all formats, docs, and tests; phase 1 correctly reused concurrent b73609337 for the published 0.21.2 binding floor; core fix 49650a0 separates match truth from highlight ranges, keeps literal truth on lowercase contains, uses Regex::is_match for zero-width truth, bounds compilation, and standardizes invalid search regex errors; release tag v0.21.3 points to c8c1f2c and contains 49650a0; main integration d7e9ae8ae raises pyproject.toml and uv.lock to >=0.21.3,<0.22.0 and adds cross-format entrypoint regressions; plans commit 71be784c marks both linked regex plans done. The two epic-level 0.21.1 binding TypeError reports are therefore resolved. Integration audit reviewed all ten non-epic main commits after epic creation and every core commit after 49650a0: a2ebe065a already adopts regex alternation in the generated sase_new_task workflow, b73609337 supplied the intermediate floor later superseded by 0.21.3, and the remaining glossary, memory, wait, VCS-log, and config changes neither duplicate nor conflict with bead search; origin/master has no commit after d7e9ae8ae. No integration edit was needed. Verification in this land session: just install built the current linked core; telemetry minimum is 0.21.3; published-minimum validation passed; an exact published sase-core-rs==0.21.3 wheel accepted regex=True; 61 focused Python fast-path, fallback, facade, project, parser, and telemetry tests passed; cargo fmt, cargo clippy with warnings denied, and cargo test workspace passed; just check-full passed every lint gate, SASE validation, committed plans, the exhaustive test lane, and flake baseline. Follow-ups: the only child PROPOSED FOLLOW-UP, from sase-i1.4.3 for chezmoi memory/provider shim drift, is an exact duplicate of ready xsmall task sase-i7; recorded independent evidence there as a +1 naming the proposing phase, and current sase validate is green, so no new task or active-epic attachment was warranted. Prior routing was rechecked: commit-resume work is on active sase-hn.8; VCS-tag flakes are on sase-hk, sase-cw, and active sase-h8; plan-approval/full-parallel flakes are on sase-ct; release/floor correction was completed as epic work; pre-existing Rust snippet parity remains ready medium task sase-i4. No child proposal was declined and no unresolved epic-caused issue remains.

[2026-08-09T15:11:21Z · sase-i1.4.land] POST-CLOSE INTEGRATION: Three commits landed on origin/master during the exhaustive landing run. Audited aa1cfc494 dev-update timing, f5fb72438 VCS-log schema-3 Python wire support, and 069d09c90 nested memory config. None changes bead-search code, the sase-core-rs floor/lock, or the generated sase_new_task regex workflow, so none duplicates, conflicts with, or needs adoption of regex search. Fast-forwarded the clean checkout from d7e9ae8ae to 069d09c90. just check passed every whole-repo gate and escalated its scoped lane to the full suite for core-identity-changed; that full suite passed. A direct post-close just symvision on 069d09c90 is clean, with only active sase-i8 MergeSummary symbols whitelisted. No reopen was warranted.

[2026-08-09T15:14:42Z · sase-i1.4.land] POST-CLOSE INTEGRATION CUTOFF: Two additional unrelated commits landed after the first post-close audit: 8b3cc3d6b splits prompt-glossary tests and 3ec02513e reads glossary settings from nested config. Audited their complete file set; neither touches bead search, the Rust binding facade, dependency floor/lock, or sase_new_task regex usage. Fast-forwarded to 3ec02513e. just check passed all gates and its 36-file scoped test lane; direct post-close just symvision is clean. Integration is verified through origin/master 3ec02513e; later unrelated commits, if any, are outside this explicit cutoff.
