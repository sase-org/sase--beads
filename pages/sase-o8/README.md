# Bead: sase-o8 — Rank saved placeholder tags by relation, recency, and frequency

[Bead Pages](../README.md) / sase-o8

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.04e](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.04e.md) · **Assignee:** `sase-o8.land`
**Created:** 2026-08-17 06:01:52 EDT · **Closed:** 2026-08-17 10:02:01 EDT
**Plan:** [202608/placeholder\_completion\_ranking.md](https://github.com/sase-org/sase--plans/blob/main/202608/placeholder_completion_ranking.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/placeholder_completion_ranking.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/placeholder_completion_ranking.md

<!-- sase:links:end -->

## Description

The `<` completion menu ranks saved placeholder tags by how strongly they relate to the prompt being written, how recently they were used, and how often they were used, and every saved row shows the same compact, colored signal the history-word menu already uses to explain its ordering.

## Notes

[2026-08-17T11:10:24Z · 04i] DISCOVERED ISSUE: Justfile's _lint-symvision recipe still carries --epic-symbol "sase-o8.2(CommonPlaceholderIndex)" and --epic-symbol "sase-o8.2(load_common_placeholder_index)" for phase sase-o8.2, which is now closed. Symvision correctly rejects these as stale ("bead 'sase-o8.2' is closed. Remove this stale --epic-symbol entry and clean up the symbol."), so 'just check'/'just lint' fail on a clean master for every agent until they're removed and CommonPlaceholderIndex/load_common_placeholder_index (src/sase/history/prompt_placeholders.py) are properly wired up, privatized, or pragma'd per sase/memory/symvision.md. Discovered while implementing the unrelated notification_modal_g_top_bottom plan; confirmed pre-existing via 'git stash' + running symvision directly on clean master (commit ded7f1a5f). This is a fresh instance of the exact recurring pattern tracked by open task sase-o7 (systemic fix: epic land should retire its own --epic-symbol entries at close time) — sase-o7 cites sase-o4's close note as the best worked example of the per-symbol resolution shape. Recommend the sase-o8 land agent remove these two entries and resolve the two symbols as part of landing this epic.

[2026-08-17T11:45:48Z · 04j] DISCOVERED ISSUE: independently reproduced the stale sase-o8.2 --epic-symbol lint failure while implementing grouping_cycle_back_to_o (unrelated tree). just check dies at lint (symvision) on Justfile lines for CommonPlaceholderIndex and load_common_placeholder_index because sase-o8.2 is closed. Corroborates 04i's earlier note on this epic and ready task sase-o7. Still recommend the sase-o8 land agent retire these two entries and resolve the two symbols as part of landing.

[2026-08-17T12:29:59Z · toobig-2x.split_file.tests.monitor.test_monitor_start.0] DISCOVERED ISSUE: just check's lint (symvision) gate is red on a tree with only tests/ changes (HEAD 7202e847b, diff = tests/monitor/*.py only, so unrelated to the reporting diff). Symvision rejects 5 Justfile _lint-symvision entries because their phase beads closed while this epic is still in progress: sase-o8.3(RankedPlaceholder), sase-o8.3(build_placeholder_ranking_context), sase-o8.3(rank_common_placeholders), sase-o8.3(rank_recent_common_placeholders) at Justfile:326-329, and sase-o8.4(load_common_placeholder_index) at Justfile:330. Error per entry: "bead 'sase-o8.3' is closed. Remove this stale --epic-symbol entry and clean up the symbol." Reproduce: just install && just _lint-symvision. Impact: every agent whose tree reaches this gate is blocked by a whitelist unrelated to their diff, until sase-o8 finishes. Note this is the mid-epic variant of the known pattern: phases 3 and 4 closed while phase 5 (sase-o8.5) is still open, so the entries went stale before the land step. Suggested handling for the o8.5/land worker: re-key the still-needed entries to a bead that is still open (sase-o8 or sase-o8.5) or wire up/privatize the symbols now, and drop the entries at close.

[2026-08-17T12:41:02Z · 04l] DISCOVERED ISSUE: independently reproduced the stale sase-o8.3 / sase-o8.4 --epic-symbol lint failure while implementing monitor_node_under_starter (unrelated tree). just check dies at lint (symvision) on the five Justfile entries for RankedPlaceholder, build_placeholder_ranking_context, rank_common_placeholders, rank_recent_common_placeholders, and load_common_placeholder_index because phases o8.3 and o8.4 are closed. Corroborates the earlier DISCOVERED ISSUE notes. Still recommend the o8.5/land worker re-key still-needed entries to an open bead or resolve the symbols now.

[2026-08-17T12:49:56Z · 04o] DISCOVERED ISSUE: independently reproduced the stale sase-o8.4 --epic-symbol lint failure while implementing bead_work_family_member_bead_association (unrelated tree). just check dies at lint (symvision) on --epic-symbol 'sase-o8.4(PlaceholderRankingMetadata)' because phase sase-o8.4 is closed. Earlier notes on this epic named sase-o8.4(load_common_placeholder_index) and the o8.3 ranking symbols; this run surfaced PlaceholderRankingMetadata as the first rejected entry. Same recommended handling: o8.5/land worker should re-key still-needed entries to an open bead or resolve the symbols now. Pattern tracked by ready task sase-o7.

[2026-08-17T13:16:49Z · sase-o7] Re-keyed Justfile --epic-symbol sase-o8.4(PlaceholderRankingMetadata) to sase-o8(PlaceholderRankingMetadata) while landing sase-o7, so the closed phase would stop redding unrelated just check runs. The symbol is still unused outside placeholder_completion.py; resolve or drop the entry at land time. sase bead close now refuses while leftover --epic-symbol entries remain.

[2026-08-17T14:02:01Z · sase-o8.land--1] Verified all five phases against the plan and the source, checked integration with
everything that landed alongside the epic, and routed every phase follow-up.

VERIFIED BY READING THE CODE AND THE FIVE COMMITS, not just the phase notes:

- o8.1 (555eba0b1) `_ranking_signal_rows.py` owns the score meter, reason chip, age
  formatter, palette and `ranking_signal_legend()`/`ranking_label_width()` behind a
  structural protocol; `_history_word_rows.py` and
  `_prompt_input_bar_completion_panel_labels.py` import them. No second meter
  implementation exists anywhere in `src/` (the `▰`/`▱` glyphs appear only in that
  module).
- o8.2 (ded7f1a5f) `_STORE_VERSION = 2` with `_READABLE_STORE_VERSIONS = {1, 2}`,
  per-entry context bags plus `context_uses`, `prompt_count`/`context_frequency` corpus
  stats, deterministic bag and vocabulary trims that log when they bite, `_add_context`
  excludes an entry's own `<text>` token, `seed_common_placeholders_from_history()`
  upgrades a v1 file in place via `_merge_seed_into_store()` keeping `count`/`last_used`
  authoritative and re-reading under the lock, and `remove_common_placeholder()` leaves
  corpus stats intact.
- o8.3 (577986af5) `prompt_placeholder_ranking.py` implements 0.50/0.30/0.20 weights, a
  14-day half-life, capped lift `log2(lift)/log2(8)` times `hits/(hits+2)` shrinkage
  gated by `RELATION_MIN_PROMPTS = 8`, a deterministic `(-score, casefold, text)` sort,
  the memo on `CommonPlaceholderIndex._ranking_memo`, and fixed-width `last_used` parsing
  with an epoch-0 fallback and age clamping. `prompt_context_tokens()` is shared by
  recording and ranking, so evidence and queries cannot drift.
- o8.4 (68aaa6863) the warm cache holds a `CommonPlaceholderIndex` while
  `common_placeholders()` still returns `list[str] | None` derived alongside it;
  `forget_common_placeholder()` drops the entry from the warm index so Ctrl+D stays
  instant; `build_indexed_placeholder_completion_result()` ranks first, hands texts to
  the Rust engine, and reattaches `PlaceholderRankingMetadata` by exact text;
  `_placeholder_highlight.py` routes through it only when the app exposes an index; and
  `placeholder_ranking`/`placeholder_ranking_signals` land in settings parsing, the JSON
  schema and `default_config.yml` defaulting to smart/true.
- o8.5 (5abf9eb64) `append_placeholder_completion_row()` appends meter then chip and
  degrades chip-first-then-meter by width; `placeholder_label_width()` measures both
  source groups with badge cells so they share one column;
  `placeholder_completion_subtitle()` implements the four-rung ladder; `docs/ace.md` and
  `docs/configuration.md` document the signals, glyphs, degradation and both settings;
  the `placeholder_common_completion_panel_120x40.png` golden was regenerated.
- Plan boundaries honored: no `../sase-core` change was needed or made, and no feature
  flag was created (`sase flag list` shows only the two pre-existing unrelated flags),
  both exactly as the plan required.

INTEGRATION: fourteen non-epic commits landed between the epic's first commit
(555eba0b1) and its last (5abf9eb64), which is HEAD -- nothing has landed since, and the
working tree is clean. Only six paths overlap between the two sets (`Justfile`,
`docs/ace.md`, `docs/configuration.md`, `src/sase/config/sase.schema.json`,
`src/sase/default_config.yml`, and the placeholder PNG golden), and because the epic's
own final commit is the newest writer of each, every one was already reconciled at
commit time; the golden's last two writers are 442d8711d then 5abf9eb64 in that order.
The adjacent ACE TUI work (procs/monitors, artifacts rail, notifications, flags CLI)
touches no placeholder-completion, ranking, or history-store code, and nothing in the
tree duplicates what this epic added.

SYMVISION: no `sase-o8` `--epic-symbol` entries remain in the `Justfile` -- the phases
retired their own (o8.3 retargeted `load_common_placeholder_index` off closed o8.2, and
o8.5 dropped `sase-o8.4(PlaceholderRankingMetadata)` when it consumed it). The five
DISCOVERED ISSUE notes on this epic from agents 04i, 04j, 04l, 04o and the
toobig-2x split worker are therefore all resolved; the systemic pattern behind them
stays with in-progress task sase-o7.

FOLLOW-UPS ROUTED (every `PROPOSED FOLLOW-UP:` note on the five phase beads):

1. o8.2's flaky
   `tests/ace/tui/modals/test_snippet_name_modal.py::test_derived_only_collision_returns_composed_template`
   -> new ready task sase-og (large). It is an ACE TUI full-parallel/pass-isolation node,
   so per sase-ct's retired-umbrella policy it became a narrow node-named task rather
   than a +1, with RELATED notes to sase-ct, to sibling-node precedent sase-ke, to
   sase-lh.2 (earliest sighting, 2026-08-14) and to sase-oe (same bounded-wait shape,
   filed the same day).
2. o8.2's and o8.5's flaky
   `tests/fakey/test_usage_limit_e2e.py::test_usage_limit_failure_disables_only_fakey_and_preserves_error`
   -> +1 on ready task sase-ob, which had been filed 31 minutes earlier for exactly this
   one-ULP `TemporaryProviderDisable` comparison. Both epic reproductions (10:55Z and
   13:07Z, on unrelated trees) are recorded there.
3. o8.3's flaky
   `tests/test_config_cache.py::test_drain_config_token_refresh_joins_

… and 2930 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-o8.1](sase-o8.1.md) | Shared ranking-signal rendering | ✓ closed | small | 2026-08-17 | 1 | 1 |
| [sase-o8.2](sase-o8.2.md) | Placeholder context store | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-o8.3](sase-o8.3.md) | Relation, recency, and frequency scoring | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-o8.4](sase-o8.4.md) | Warm cache, menu, and settings wiring | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-o8.5](sase-o8.5.md) | Ranking signals in the placeholder panel | ✓ closed | medium | 2026-08-17 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-o8: Rank saved placeholder tags by relation, recency, and frequency [closed]"]
    n1["sase-o8.1: Shared ranking-signal rendering [closed]"]
    n2["sase-o8.2: Placeholder context store [closed]"]
    n3["sase-o8.3: Relation, recency, and frequency scoring [closed]"]
    n4["sase-o8.4: Warm cache, menu, and settings wiring [closed]"]
    n5["sase-o8.5: Ranking signals in the placeholder panel [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n5
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-o8.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-o8.1/README.md) | [sase-o8.1](sase-o8.1.md) | 1 |
| [bbugyi200.athena.sase-o8.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-o8.2/README.md) | [sase-o8.2](sase-o8.2.md) | 1 |
| [bbugyi200.athena.sase-o8.3](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-o8.3.md) | [sase-o8.3](sase-o8.3.md) | 1 |
| [bbugyi200.athena.sase-o8.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-o8.4/README.md) | [sase-o8.4](sase-o8.4.md) | 1 |
| [bbugyi200.athena.sase-o8.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-o8.5/README.md) | [sase-o8.5](sase-o8.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`555eba0`](https://github.com/sase-org/sase/commit/555eba0b13d7392912e34567180c057a79c936e0) | refactor(ace-tui): extract shared ranking-signal rendering | [sase-o8.1](sase-o8.1.md) | 2026-08-17 06:33:12 EDT |
| sase | [`ded7f1a`](https://github.com/sase-org/sase/commit/ded7f1a5f05e4d2c1554cd75677f874b7eac6b1f) | feat(history): persist placeholder context bags and corpus stats | [sase-o8.2](sase-o8.2.md) | 2026-08-17 06:58:24 EDT |
| sase | [`577986a`](https://github.com/sase-org/sase/commit/577986af5e33db57346e8c622845ed14e7c03b03) | feat(history): rank common placeholders by relation, recency, and frequency | [sase-o8.3](sase-o8.3.md) | 2026-08-17 07:46:19 EDT |
| sase | [`68aaa68`](https://github.com/sase-org/sase/commit/68aaa68634d2462af15fea43c10c9e8dc62a549c) | feat(ace-tui): rank saved placeholder tags from the warm cache | [sase-o8.4](sase-o8.4.md) | 2026-08-17 08:27:25 EDT |
| sase | [`5abf9eb`](https://github.com/sase-org/sase/commit/5abf9eb64e3cc85b50ccf5d91d77f78c4a83a767) | feat(ace-tui): render ranking evidence on placeholder completion rows | [sase-o8.5](sase-o8.5.md) | 2026-08-17 09:09:12 EDT |
