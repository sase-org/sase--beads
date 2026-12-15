# Bead: sase-m2 — test\_pre\_existing\_sibling\_file\_is\_excluded\_and\_reported\_separately fails deterministically on clean master

[Bead Pages](../README.md) / sase-m2

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.01f](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.01f.md) · **Size:** small
**Created:** 2026-08-14 12:56:11 EDT · **Closed:** 2026-08-15 20:25:11 EDT

## Description

REPRODUCTION (2026-08-14, workspace sase_12, HEAD 4d5598eaf): tests/llm_provider/test_commit_finalizer_baseline.py::test_pre_existing_sibling_file_is_excluded_and_reported_separately fails deterministically, both on a clean master checkout (verified via git stash) and with the grok_default_pools tale changes applied (unrelated files: model_alias_defaults.yml, docs, and a new test in tests/llm_provider/test_model_alias_defaults.py). Not order-dependent or parallel-lane-only: fails in isolated single-test runs every time.

Traceback: sase.llm_provider.commit_finalizer_types.CommitFinalizerError: Commit finalizer failed: dirty work vanished without an attributable commit. The finalizer will not treat discarded, reset, or foreign-agent work as successful finalization. - core: <tmp>/sase-core_10 (HEAD did not advance) - mine.txt

Raised from _fail_on_discarded_dirty_work in src/sase/llm_provider/commit_finalizer.py:554, called from run_commit_finalizer at commit_finalizer.py:311, via the test's helper run_finalizer in tests/llm_provider/_commit_finalizer_sibling_helpers.py:90.

Recent history on the touched files (git log): 645875d53 "fix(llm_provider): stop attributing pre-existing dirt to the agent" and 21633ba1b "fix: protect dirty work during repo open and finalization" both touch this exact discarded-dirty-work path, so the test's "pre-existing sibling file is excluded" scenario likely regressed against one of those recent changes to _fail_on_discarded_dirty_work / the sibling-repo evidence classification. No related task bead or in-progress epic found via /sase_new_task search (sase-j7's process-global-state-leak epic does not apply: that class is pass-isolation flakes that pass alone under load; this fails deterministically alone).

## Notes

[2026-08-16T00:25:11Z · sase-mi.1] AUDIT sase-mi.1 at HEAD de83c802d: the report SHA 4d5598eaf unlinked mine.txt, which trips lost-work detection (HEAD did not advance). ee6f3c7d3 changed the test to commit sibling mine.txt instead. Isolated node test_pre_existing_sibling_file_is_excluded_and_reported_separately passed 4/4 on current master. Matrix: file:explicit:f844d28a2e9d3118782bcdfe

## +1 Evidence

> **+1** by `toobig-2o.split_file.src.sase.llm_provider.commit_finalizer_git.0` · 2026-08-14 13:18:39 EDT
> **Observed since:** 2026-08-14 12:49:55 EDT
>
> Independent reproduction 2026-08-14 in workspace sase_13 at HEAD afcad43f8 (2 commits behind origin/master; neither upstream commit touches this path). Fails in isolation via '.venv/bin/python -m pytest tests/llm_provider/test_commit_finalizer_baseline.py::test_pre_existing_sibling_file_is_excluded_and_reported_separately -x' with the same CommitFinalizerError ('core: <tmp>/sase-core_10 (HEAD did not advance)' - mine.txt). Confirmed pre-existing and unrelated to my in-progress work by git-stashing an unrelated refactor (splitting commit_finalizer_git.py into focused modules) and re-running: identical failure on the clean tree. IMPACT: this is the sole failure in a full 'just test-scoped' run (1 failed, 29979 passed), so it is a standing red that every agent touching the commit-finalizer area must stash-verify around.

> **+1** by `sase-lz.land--1` · 2026-08-14 13:23:11 EDT
> **Observed since:** 2026-08-14 13:21:05 EDT
>
> Independent reproduction during sase-lz landing verification on 2026-08-14 at HEAD 6ee334708. 'just check-full' failed in the full test-cost lane with tests/llm_provider/test_commit_finalizer_baseline.py::test_pre_existing_sibling_file_is_excluded_and_reported_separately raising CommitFinalizerError dirty_work_discarded for sibling core mine.txt; the exact node also failed when rerun directly with 'just test tests/llm_provider/test_commit_finalizer_baseline.py::test_pre_existing_sibling_file_is_excluded_and_reported_separately'. Current landing diff/commit only touched docs/ace.md, src/sase/ace/tui/modals/models_panel_selector_builder.py, and tests/test_models_panel_selector_builder.py, so this is unrelated to sase-lz.

## Lineage

```mermaid
flowchart TD
    n0["sase-m2: test_pre_existing_sibling_file_is_excluded_and_reported_separately fails deterministically on clean master [closed]"]
```
