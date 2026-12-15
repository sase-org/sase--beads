# Bead: sase-1wv.4 — Anchor the prompt composer and fold the Agents-tab tour

[Bead Pages](../README.md) / [sase-1wv](README.md) / sase-1wv.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8p.plan` · **Assignee:** `sase-1wv.4` · **Size:** medium
**Created:** 2026-12-08 18:45:01 EST · **Closed:** 2026-12-08 19:33:23 EST
**Plan:** [202612/sase\_blog\_anchor\_fold\_cut.md](https://github.com/sase-org/sase--plans/blob/main/202612/sase_blog_anchor_fold_cut.md)

## Description

tui: anchor the prompt composer with a verified feature inventory and macro LSP, and fold decks/cards/blocks into why_a_tui as the Agents-tab tour with the mobile correction.

## Notes

[2026-12-09T00:33:06Z · sase-1wv.4] PROPOSED FOLLOW-UP: (memory) glossary:agent-data-deck lists four built-in decks — the code (src/sase/ace/tui/widgets/decks/spec.py DECK_SPECS) and docs/reference/tui/agent-statuses.md have five, adding RECORD (≡, picker key r: Lifecycle, Provenance, Relations, Links); the strand also omits `r` from its `p` picker keys (m, f, t, n). Found while verifying the Agents-tab tour for decks_cards_and_blocks on 2026-12-08.

[2026-12-09T00:33:23Z · sase-1wv.4] Applied via bob CLI (vault commits af475b516, 73544c1f6, pushed to origin/master). the_prompt_composer: seed → anchor, section macros → tui, overriding the ⏭️ Later Rec at Bryan's request. Added 5 notes: verdict; a dated feature inventory with each feature verified in docs/reference/tui/prompt-*.md, snippets.md, prompts-overlay.md, and the _prompt_input_bar_* code; a macro LSP note (sase lsp, the sase_macro_lsp crate in sase-core, sase-nvim's <C-t> LSP-first dispatcher, all verified); a PROPOSED CLAIM that keeps 'Maybe I spent too much time polishing it' as the self-critique; and the demotion option into why_a_tui. decks_cards_and_blocks: seed → fold → why_a_tui (section tui), overriding the Later Rec at Bryan's request. Added 5 notes: verdict; an Agents-tab tour (5 decks, cards, blocks with (/), z folding, \ and | splits, ,k hijack, F fork), each item checked in docs and in default_config.yml/mode_keymaps.py; a code check that decks are presentation only (static spec.py registry, only layout persisted, no deck type in sase-core or the gateway) backing the PROPOSED CLAIM; and a Telegram/mobile note. sase_gateway was verified in sase-core and the private sase-org/sase-android Kotlin/Compose app was opened read-only (27 commits, last 2026-10-17, tagged [VERIFY on publish]). The runbook scopes it to private distribution, not the Play Store, and no iOS client exists. Default wording is 'a private Android MVP exists'; Bryan's 'planned' is recorded as the alternative. bob records check: 0 errors, 0 warnings. bob albums check: ok, with one expected album_tracks_stale warning for sase_blog_zettel, left for the integration phase's albums sync. No sase-repo changes.

## Dependencies

- **Depends on:** [sase-1wv.3](sase-1wv.3.md) ✓ · ⧖ 2026-12-08
- **Blocks:** [sase-1wv.5](sase-1wv.5.md) ✓ · ⧖ 2026-12-08

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wv.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wv.land/README.md

<!-- sase:referenced-by:end -->
