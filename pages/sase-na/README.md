# Bead: sase-na — Rank Ctrl+T history words by relation, recency, and frequency

[Bead Pages](../README.md) / sase-na

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.03s.w0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.03s.w0.md) · **Assignee:** `sase-na.land`
**Created:** 2026-08-16 12:13:35 EDT · **Closed:** 2026-08-16 17:02:42 EDT
**Plan:** [202608/word\_completion\_ranking.md](https://github.com/sase-org/sase--plans/blob/main/202608/word_completion_ranking.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/word_completion_ranking.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/word_completion_ranking.md

<!-- sase:links:end -->

## Description

The Ctrl+T history-word menu ranks candidates by how strongly they relate to the words already in the prompt, how recently they were used, and how often they were used, and every row shows a compact, colored signal explaining why it ranks where it does.

## Notes

[2026-08-16T18:26:21Z · 044--1] DISCOVERED ISSUE: monitored just check-full z2awr5avszsa on master 71061cead and an exact isolated 'just _lint-symvision' reproduction both fail only because Justfile still names five temporary epic symbols under closed phase sase-na.2: RankedWord, WordRankingContext, build_word_ranking_context, rank_history_words, and rank_recent_history_words. Commit b0585490e introduced the scoring engine; active phase sase-na.3 explicitly owns wiring it into the warm cache and history-word menu, so that phase must retarget/remove the temporary exemptions as the production consumers land. This is unrelated to supervisor-owned proc epic sase-m9; no standalone task bead was created because active epic sase-na is the causal owner.

[2026-08-16T18:27:06Z · 044--1] DISCOVERED ISSUE: monitored just check-full z2awr5avszsa on master 71061cead and an exact isolated 'just _lint-symvision' reproduction both fail only because Justfile still names five temporary epic symbols under closed phase sase-na.2: RankedWord, WordRankingContext, build_word_ranking_context, rank_history_words, and rank_recent_history_words. Commit b0585490e introduced the scoring engine; active phase sase-na.3 explicitly owns wiring it into the warm cache and history-word menu, so that phase must retarget/remove the temporary exemptions as the production consumers land. This is unrelated to supervisor-owned proc epic sase-m9; no standalone task bead was created because active epic sase-na is the causal owner.

[2026-08-16T18:35:24Z · sase-m9.land] DISCOVERED ISSUE: Independently reproduced by sase-m9.land in workspace sase_12 on master 71061cead, corroborating the two 044--1 notes above. The blast radius is wider than check-full: plain 'just check' also fails, so every agent in every workspace is blocked from the mandatory pre-reply gate regardless of diff. My diff touches only src/sase/monitor/store.py and tests/monitor/test_monitor_store_reconcile.py; the run passed fmt (python), fmt (markdown), keep-sorted, ruff, mypy, feature-flag schema, pyscripts, test-waits, changelog, and patch/stitch terminology, then failed lint (symvision) with the same five 'bead sase-na.2 is closed' errors for RankedWord, WordRankingContext, build_word_ranking_context, rank_history_words, and rank_recent_history_words (Justfile lines 334-338). Running phase sase-na.3 owns retargeting them at its production consumers. Recorded here rather than as a task bead because active epic sase-na is the causal owner.

[2026-08-16T19:13:49Z · sase-n8.6] DISCOVERED ISSUE (fourth independent reproduction, while implementing unrelated plan launch_control_alias_history_panel.md): 'just _lint-symvision' still fails on master (a892dce3a, verified via git stash) with the same five closed-bead sase-na.2 stale --epic-symbol entries already reported above (RankedWord, WordRankingContext, build_word_ranking_context, rank_history_words, rank_recent_history_words). Corroborating the 044--1 and sase-m9.land notes above — recording here rather than filing a task bead per those notes' guidance that active phase sase-na.3 is the causal owner and must retarget/remove the temporary exemptions as its production consumers land.

[2026-08-16T20:15:18Z · 04a] DISCOVERED ISSUE: just check fails at lint (symvision) because the Justfile still passes --epic-symbol "sase-na.4(HistoryWordCompletionMetadata)" but phase bead sase-na.4 is closed. Symvision error: "bead 'sase-na.4' is closed. Remove this stale --epic-symbol entry and clean up the symbol." Reproduction: just check (or just lint) on current master. Discovered while running just check for an unrelated change (restoring Gemini 3.7 Flash High to @xsmall only, plan restore_gemini_xsmall_only.md). The land phase should remove this stale exemption and clean up the now-unwhitelisted HistoryWordCompletionMetadata symbol before the epic's tree lands.

[2026-08-16T20:23:40Z · 049] DISCOVERED ISSUE: Independently reproduced during agy_usage_limit_and_provider_attribution verification on 2026-08-16. just check reached lint (symvision) after the earlier static gates passed, then failed because Justfile still passes --epic-symbol "sase-na.4(HistoryWordCompletionMetadata)" but phase bead sase-na.4 is closed. This corroborates the existing 04a note; the active word-completion ranking epic owns removing/retargeting this temporary exemption and cleaning up the symbol. The local diff only touches agy usage-limit detection, anonymous workflow metadata reconciliation, and focused tests.

[2026-08-16T20:43:43Z · sase-n4.5.land] DISCOVERED ISSUE: sase-n4.5 landing just check on master eba0eab7 fails Symvision on unused public build_score_meter and format_reason_chip in _history_word_rows.py. These landed in active epic phase sase-na.4 (commit e7b2a30f); no standalone task because active epic sase-na is the causal owner. Its land pass should privatize/delete the unused exports after descendants finish.

[2026-08-16T21:02:42Z · sase-na.land] Verified all four phases against plan 202608/word_completion_ranking.md by reading the source and the epic's commits (ed39dd0b8, b0585490e, 101af7242, e7b2a30fb), not just the phase notes.

INDEX (sase-na.1, ed39dd0b8): src/sase/history/prompt_word_index.py builds the immutable PromptWordIndex with the planned fields, bisect prefix lookup over folded_keys, CSR prompt/word postings, fixed-width _parse_sase_timestamp_epoch, the 32-entry per-shard tokenization cache keyed on (path, mtime_ns, size, min_length), and the _PROMPT_WORD_RE tokenizer; shard_limit/prompt_limit truncation is logged when it bites.

RANKING (sase-na.2, b0585490e): src/sase/history/prompt_word_ranking.py implements the documented score (0.50 relation + 0.30 recency + 0.20 frequency) with log1p-saturated frequency, 7-day recency half-life, and shrunk capped-lift relation gated on RELATION_MIN_PROMPTS; context memoized on the index instance, so a rebuild cannot serve stale relation scores. Confirmed rank_history_words truncates only the ranked rows and returns the FULL match list as shared_extension_source, which is what keeps Ctrl+T narrowing correct past HISTORY_WORD_MAX_ROWS.

WIRING (sase-na.3, 101af7242): the app-global cache holds (index, deletions) with split source tokens so a deletions-only change skips the index rebuild; forget_history_prompt_word() mutates only the deletion set, so Ctrl+D no longer rebuilds; build_indexed_history_word_completion_result() feeds smart or zero-score recent candidates through HistoryWordCompletionMetadata; prompt-local words order nearest-first; word_ranking and word_ranking_signals reached PromptCompletionSettings, default_config.yml, and sase.schema.json.

SIGNALS (sase-na.4, e7b2a30fb): _history_word_rows.py renders the largest-remainder 5-cell meter, the reason chip, and the border-subtitle legend, degrading chip-then-meter by width and falling back to plain rows for recent mode, the loading placeholder, and word_ranking_signals: false.

INTEGRATION: reviewed all 22 non-epic commits landed since ed39dd0b8 and the file overlaps between them and the epic. Phase 4 already sits on top of sase-n9.2's 233657db3 (family plan previews), so its history_word_completion_subtitle branch coexists correctly with agent_completion_subtitle in show_file_completions(); the feature-flag lint (76c332bd5, fa6d8229c) accepts the epic's two new schema keys -- 'lint (feature flags)' is green.

REMAINING EPIC WORK, FINISHED IN b5b7f761b: (1) build_prompt_word_index's stop_after_mru_words/deleted_words parameters existed only for the MRU early-stop in prompt_words.py, which sase-na.3 deleted; nothing had passed them since, and the mid-prompt truncation they guarded would have corrupted document frequencies, so they are removed. (2) build_score_meter and format_reason_chip were public with no non-test consumer and failed 'just check' at lint (symvision); privatized per sase/memory/symvision.md step 2. (3) The prompt_words.py deletion left dangling references in a prompt_placeholders.py docstring and in docs/configuration.md's ace.prompt_completion source list; both retargeted. (4) docs/configuration.md still described history candidates as appearing in most-recently-used order and never documented word_ranking or word_ranking_signals; both added to the YAML block, the field table, and the prose. (5) Regenerated history_word_completion_panel_120x40.png, stale because sase-m6.9 moved the top-bar grouping-cycle hint from 'o' to 'B'.

VERIFICATION: from-scratch 'just install'; 'just check' green on every stage except lint (symvision); 'just test-scoped' 1493 passed; 420 focused tests across tests/history and the completion suites passed; the regenerated PNG golden passes. The one red stage fails only on four sase-n8-owned symbols in alias_history_rendering.py, reproduced via git stash on unmodified master BEFORE my changes, so no sase-na symbol remains in it.

FOLLOW-UP OUTCOMES (7 proposals across the child beads): (1) six tests/test_file_panel.py failures -> +1 on existing task sase-nk with independent reproduction. (2) the sase-n8 symvision blocker I found -> DISCOVERED ISSUE note on active epic sase-n8, no task bead, since sase-n8.8/.9 are still in progress and sase-n8.6 created the symbols. (3) repo-wide PNG golden drift -> DISCOVERED ISSUE note on active epic sase-m6; I corrected sase-na.4's attribution (it blamed a 'top-right badge' and commit e38d7b80f) by pixel-diffing the goldens: the changed region is the top-bar keymap hint and the cause is sase-m6.9's o->B move. (4) pytest tmpdir cleanup race -> new task sase-nr (large), filed with the honest note that it did not reproduce during landing. (5) stale sase-n9 --epic-symbol entries -> DECLINED as a new task: already tracked by sase-nm and already absent from the Justfile; recorded that status on sase-nm. (6) test_bead_cli_golden_contract[stats] extra 'Flags: 0' line and (7) test_var_integration schema_version 22-vs-21, plus the test_logs_pane and test_config_init_handler order-de

… and 145 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-na.1](sase-na.1.md) | Prompt-word corpus index | ✓ closed | medium | 2026-08-16 | 1 | 1 |
| [sase-na.2](sase-na.2.md) | Relation, recency, and frequency scoring | ✓ closed | medium | 2026-08-16 | 1 | 1 |
| [sase-na.3](sase-na.3.md) | Warm cache, menu, and settings wiring | ✓ closed | medium | 2026-08-16 | 1 | 1 |
| [sase-na.4](sase-na.4.md) | Ranking signals in the completion panel | ✓ closed | medium | 2026-08-16 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-na: Rank Ctrl+T history words by relation, recency, and frequency [closed]"]
    n1["sase-na.1: Prompt-word corpus index [closed]"]
    n2["sase-na.2: Relation, recency, and frequency scoring [closed]"]
    n3["sase-na.3: Warm cache, menu, and settings wiring [closed]"]
    n4["sase-na.4: Ranking signals in the completion panel [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-na.1](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-na.1.md) | [sase-na.1](sase-na.1.md) | 1 |
| [bbugyi200.athena.sase-na.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-na.2/README.md) | [sase-na.2](sase-na.2.md) | 1 |
| [bbugyi200.athena.sase-na.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-na.3/README.md) | [sase-na.3](sase-na.3.md) | 1 |
| [bbugyi200.athena.sase-na.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-na.4/README.md) | [sase-na.4](sase-na.4.md) | 1 |
| [bbugyi200.athena.sase-na.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-na.land/README.md) | [sase-na](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ed39dd0`](https://github.com/sase-org/sase/commit/ed39dd0b886b7dcccd96a859aa856913b430787a) | feat: add prompt-word history index | [sase-na.1](sase-na.1.md) | 2026-08-16 13:21:31 EDT |
| sase | [`b058549`](https://github.com/sase-org/sase/commit/b0585490e2457e0ee78c7eee9ed9d5d4ae7b5450) | feat(history): add prompt word ranking engine | [sase-na.2](sase-na.2.md) | 2026-08-16 14:10:17 EDT |
| sase | [`101af72`](https://github.com/sase-org/sase/commit/101af72428a1fc4f3c3c51f8cc25c57900c0adcb) | feat(history): wire ranked word completion into the history-word menu | [sase-na.3](sase-na.3.md) | 2026-08-16 15:20:00 EDT |
| sase | [`e7b2a30`](https://github.com/sase-org/sase/commit/e7b2a30fb39858cd00cd1fb3d26e6791a7587ba3) | feat(history): render ranking signals in history-word completion rows | [sase-na.4](sase-na.4.md) | 2026-08-16 16:12:44 EDT |
| sase | [`b5b7f76`](https://github.com/sase-org/sase/commit/b5b7f761b2f20e22e831abdc8a0baf450adf2a5e) | refactor(history): land the word-ranking epic's leftovers | [sase-na](README.md) | 2026-08-16 16:48:23 EDT |
