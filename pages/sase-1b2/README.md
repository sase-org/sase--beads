# Bead: sase-1b2 — Finalizers on the Agents tab - FINALIZING rows, Reply receipts, and the ⊛ FINAL deck

[Bead Pages](../README.md) / sase-1b2

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0sr](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0sr.md) · **Assignee:** `sase-1b2.land`
**Created:** 2026-09-27 05:49:28 EDT · **Closed:** 2026-09-27 20:15:35 EDT
**Plan:** [202609/agents\_tab\_final\_deck.md](https://github.com/sase-org/sase--plans/blob/main/202609/agents_tab_final_deck.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/agents_tab_final_deck.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 12 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/agents_tab_final_deck.md

<!-- sase:links:end -->

## Description

Sase finalizers become first-class on the Agents tab at four zoom levels over one provider-neutral data layer. At a glance, rows show a FINALIZING phase and a ⊛ chip while finalizers run or after a non-success. In context, each shell's Reply phase ends with a short ⊛ FINAL receipt. To diagnose, a new ⊛ FINAL deck has an Overview card plus one card per finalizer instance and one card block per run, with attempts, operations, steps, typed evidence, diagnostics and gated live tails. For authors, the Overview and a read-only `sase final status` run view explain selection, declarations and drift. A controller progress journal (which also records handoff skips), uniform operation records, a step channel, bounded live logs, an agent_meta summary, and one Rust-core projection feed every surface. Nothing in the model is commit-specific, so future finalizers render well on day one.

## Notes

[2026-09-27T10:07:10Z · 0t2] CROSS-EPIC COORDINATION with sase-1b1 (deck views: badge, `P`, per-panel view policies, plan:202609/deck_views.md). The two epics run concurrently and edit the same deck-panel code, and neither plan mentions the other.
Overlap map:
- 1b2.9/1b2.10 <-> 1b1.1: DeckPanelState, with_* helpers, deck-state persistence.
- 1b2.11 <-> 1b1.2/1b1.3/1b1.4: deciders, block host, transitions, rail.
- 1b2.9/1b2.14 <-> 1b1.4/1b1.5: titles, subtitle, panel chrome, palette, footer, help, deck-set tests.
- 1b2.17 <-> 1b1.4: rail cue on run blocks.
- 1b2.19 <-> 1b1.6: goldens and bench.
- 1b2.20 <-> 1b1.7: docs.
Likely order: 1b1's 7-phase chain finishes before 1b2.14+, so FINAL registration must include 1b1's view sites. The live races are 1b2.9/1b2.10 vs 1b1.1 and 1b2.11 vs 1b1.2-1b1.4. Each affected phase bead carries specific instructions.

SHARED RULES (the same list is on both sase-1b1 and sase-1b2; these are defaults the user may override):
R1 Scope: deck views stay Main+Files only. FINAL, like Tools, is permanently AUTO: no title badge; `P` and the "Deck view: ..." palette commands are unavailable; no `final` key in persisted `views`. Its spread/paged and block modes stay automatic. The epic that lands second records `PROPOSED FOLLOW-UP: extend deck views (policy, badge, P) to the FINAL deck`.
R2 Explicit dispatch: view code tests `deck is DeckId.MAIN` / `deck in (MAIN, FILES)`, never "not Tools" or an else fall-through (1b2.9's rule). `DeckViewPolicies.for_deck()` returns AUTO, and `with_deck()` rejects every deck other than Main/Files.
R3 State: `DeckPanelState` carries both `views` (1b1.1) and the per-deck preferred-card mapping (1b2.10). `with_panel_deck`, `with_preferred_card`, `with_panel_view`, `layout.new_panel_for_deck`/`choose_new_panel` and `area_state_from_snapshot` build panels with `dataclasses.replace` or keyword args, never positionally. Deck switches keep both fields; new panels start AUTO.
R4 Persistence: both are additive optional panel fields, and `SCHEMA_VERSION` stays 1. Target entry: `{"deck", "preferred_card", "preferred_cards": {...}, "views": {"main", "files"}}`. Each decoder ignores the other's key. Round-trip and legacy tests cover an entry carrying both. A `final` panel decoded to Main (flag off) keeps its `views`.
R5 Engine: after 1b2.11, 1b1's `forced_deck_mode`/`forced_block_mode` early returns live in the generalized deciders (`_decide_document_mode(deck)` and the generic block decider) and read `view_policy(deck)`, which is AUTO for FINAL. 1b1's view-change path (`_apply_main_view_change`, generation counter, pending anchor, spread-target restore) stays Main-only on top of the generic host accessors.
R6 Chrome: the badge appears for Main/Files only. FINAL keeps tab-only title rungs and, with more than 4 tabs, skips the full rungs like Files. `deck_subtitle()` drops `spread` (1b1.4) and gains FINAL's styled `final <glyph>` segment (1b2.14); the two changes are compatible. The rail cue (`page N/M` / `all N`) derives from the host's actual block mode, so FINAL's run-block rail shows it too.
R7 Goldens: 1b2's rule that pre-cutover goldens stay pixel-identical means identical to the master you rebased on, which may already carry 1b1's badge goldens and `agents_deck_view_*`. 1b1 goldens use `ace_final_deck` at its default (off). 1b2.19 re-baselines and inspects every golden its flag removal changes, 1b1's included.
R8 Keys, palette, help, footer: app-level `P` and the picker's `n`/`N` do not collide. Merge help rows, palette commands, footer kwargs and tests with hard-coded deck sets or command counts additively.
R9 Docs: whichever docs phase lands second states the interaction (views are Main/Files only; FINAL always pages automatically, has no badge, and `P` does not apply there) and keeps the two glossary follow-ups consistent (a "Deck View" strand; agent-data-deck lists FINAL).

LAND AGENT: on master, confirm that DeckPanelState keeps both `views` and the per-deck preferred-card mapping; that FINAL is excluded from deck views everywhere (no badge; `P`, footer and palette view commands unavailable); that 1b1's pilots and `agents_deck_view_*` goldens still pass after 1b2.11/1b2.19; and triage the R1 follow-up.

[2026-09-27T11:54:45Z · sase-1ah.8.4.land] DISCOVERED ISSUE (sase-1ah.8.4.land, sase HEAD bc7144574): just symvision exits 1. The error is 'Private functions/classes should not be imported: _root_represents_member in src/sase/ace/tui/models/agent_session_members.py'. src/sase/ace/tui/models/_loaders/_meta_enrichment_status.py:17 imports it, and this epic's 988af8f3b (sase-1b2.7) added that import. Make the helper public or keep the consumer in-module per Symvision.

[2026-09-27T12:35:56Z · sase-1ab.land] DISCOVERED ISSUE (sase-1ab land agent, sase master 7b20f4c1c): three failures trace to this epic's commits. (1) mypy: src/sase/ace/tui/models/agent_bundle.py:116 [arg-type], dataclasses.asdict(value) receives DataclassInstance | type[DataclassInstance]. The dataclasses.is_dataclass guard also admits classes (988af8f3b, sase-1b2.7). (2) 988af8f3b bumped the AGENT_ARTIFACT_INDEX_SCHEMA_VERSION mirror to 34 but left two pin tests at 33: tests/core/test_agent_alias_history_wire.py::test_alias_history_schema_versions_are_pinned and tests/core/test_agent_output_variable_history_wire.py::test_history_schema_versions_are_pinned (assert 34 == 33). (3) tests/test_timezone_display_guard.py::test_no_system_clock_display_sites flags src/sase/ace/tui/widgets/prompt_panel/_agent_finalizer_receipt.py:45 'return datetime.fromtimestamp(started)' (5dac33451, sase-1b2.8). All three are deterministic in the full fast suite and a serial rerun. Heads-up: the turn-rename contract flip (child of sase-1ab) will take artifact index schema 35, because this epic's core change already used 34.

[2026-09-27T14:33:17Z · sase-1b6.land] DISCOVERED ISSUE: sase-1b6.1 (2026-09-27) hit 2 clippy-1.95.0 -D warnings denies in crates/sase_core/src/finalizer/run_view/decode.rs (added by f52fa7c sase-1b2.2 / e53d7a5 sase-1b2.3) while running sase tool run check in sase-core; reproduced on clean base via ./scripts/check.sh clippy. Umbrella pre-existing-clippy task is sase-1an (+1 recorded); the decode.rs lints are this epic's to clear before landing.

[2026-09-27T18:43:17Z · sase-1b1.land] DISCOVERED ISSUE (sase-1b1.land, sase master 372ecc97c3, full lane of `sase tool run -k check` run 81ef0cb11e86e4cdaaa8b70cfeb11615): four master-red items trace to this epic's commits. Item (1) reproduces identically with the sase-1b1 landing diff stashed; (2) and (3) live in files that diff does not touch.
(1) FINAL deck tests fail deterministically (serial and parallel): tests/ace/tui/widgets/decks/test_card_document_view.py::test_card_document_decks_is_main_only (assert CARD_DOCUMENT_DECKS == (MAIN,), but 482ec80ff9 sase-1b2.14 added FINAL); tests/ace/tui/widgets/decks/test_deck_picker.py::test_picker_catalog_covers_every_deck (set(DECK_PICKER_KEYS) != set(DECK_CYCLE) once FINAL registers); tests/ace/tui/widgets/decks/final/test_final_live.py::test_slow_retrying_finalizer_projects_active_tail_end_to_end (instance.attempts == [] instead of [(1,'failed'),(2,'running')]).
(2) tests/ace/tui/test_app_import_budget.py fails on module count, not CPU: 3405 >= _MAX_MODULE_COUNT 3400, deterministic. The finalizer package enters the TUI startup closure through src/sase/ace/tui/models/finalizer_row_state.py:16 (5dac33451a, sase-1b2.8), reached via prompt_panel._agent_display_clan_identity -> _agent_list_render_agent_status; about 60 sase.finalizers.* / commit_finalizer_* modules load at app import. Deferring that import (or trimming the chain) is the fix; sase-1b1 adds only 2 startup modules. Distinct from sase-1ai (CPU-time flake).
(3) symvision unused publics from this epic's modules: RunView* and run_view_*_from_dict in src/sase/core/finalizer_run_view.py plus runner_identity_from_mapping in src/sase/finalizers/run_view_inputs.py (65c016a897); format_run_duration, run_duration_seconds, run_start_time, run_status_bucket in decks/final/run_blocks.py (01994b5299); DeckSpec in decks/spec.py (88fee8ce3d, sase-1b2.9); cap_text, choose_headline, journal_path (beb1db054d); latest_step_summary, read_steps_tail (7b20f4c1c2); operation_filename (d3493f71ae); run_phase_style (5dac33451a, sase-1b2.8); FinalStatusError in src/sase/finalizers/cli.py (a0b25eea56, sase-1b2.13). The non-finalizer reds are tracked in sase-1ay.
(4) R1 status: sase-1b1 has NOT closed yet. Its landing found remaining epic work (D10 P-transition budgets, live wide/narrow drive) and hands off to a child plan, so whichever epic closes second still owns `PROPOSED FOLLOW-UP: extend deck views (policy, badge, P) to the FINAL deck`. On master, FINAL shows no badge and P is unavailable there (test_deck_view_main_pilot.py::test_final_panel_shows_no_badge_and_no_cycle passes).

[2026-09-27T21:19:20Z · bryanbugyi34@gmail.com] Lander agent should implement the proposed memory file changes.

[2026-09-28T00:15:35Z · sase-1b2.land] LANDED by sase-1b2.land (sase master 965248789b + landing diff; sase-core 924884e).

VERIFIED: all 20 phases closed and their notes addressed. Source and commits beb1db054..5a60113e1 cover the journal, status summary, op records, step channel/live sink, the Rust run_view (f52fa7c/e53d7a5), the Python facade/collector, sase final status, DeckSpec, per-deck preferred cards, CardDocumentView, the FINAL deck (Overview, instance cards, run blocks, live tail), flag removal (sase-1b5 closed) and docs. Epic-note reds, rechecked: _root_represents_member, agent_bundle mypy, the FINAL deck tests and the symvision unused-publics are all fixed on master (mypy is clean repo-wide), and the decode.rs clippy denies no longer fire on clippy 1.98.

FIXED IN LANDING: two schema pin tests 33->34; five FINAL clock sites routed through sase.core.time (the receipt, declaration and run-block times now match the configured-tz START; 12 FINAL goldens re-baselined and inspe

… and 2428 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1b2.1](sase-1b2.1.md) | finalizer\_status summary field on the Rust agent-scan wire | ✓ closed | small | 2026-09-27 | 1 | 1 |
| [sase-1b2.10](sase-1b2.10.md) | Per-deck sticky preferred cards | ✓ closed | small | 2026-09-27 | 1 | 1 |
| [sase-1b2.11](sase-1b2.11.md) | A generic card-document view and block host beyond Main | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1b2.12](sase-1b2.12.md) | Python run-view facade, artifact collector, and end-to-end proof | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1b2.13](sase-1b2.13.md) | Read-only sase final status run view | ✓ closed | small | 2026-09-27 | 1 | 1 |
| [sase-1b2.14](sase-1b2.14.md) | Register the ⊛ FINAL deck with its loader, availability, and chrome | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1b2.15](sase-1b2.15.md) | The Overview card | ✓ closed | small | 2026-09-27 | 1 | 1 |
| [sase-1b2.16](sase-1b2.16.md) | Generic instance cards with commit and command enrichers | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1b2.17](sase-1b2.17.md) | One card block per run on session containers | ✓ closed | small | 2026-09-27 | 1 | 1 |
| [sase-1b2.18](sase-1b2.18.md) | Live tails, following, and the 1 Hz tick for the selected agent | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1b2.19](sase-1b2.19.md) | Remove the flag, add goldens, inspect live, and bench | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1b2.2](sase-1b2.2.md) | FinalizerNodeView projection - decoders, precedence, and selection | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1b2.20](sase-1b2.20.md) | User and plugin-author docs for finalizer visibility | ✓ closed | small | 2026-09-27 | 1 | 1 |
| [sase-1b2.3](sase-1b2.3.md) | FinalizerNodeView detail - attempts, operations, evidence, and runs | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1b2.4](sase-1b2.4.md) | Controller progress journal, handoff skips, and the row summary writer | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1b2.5](sase-1b2.5.md) | One uniform operation record across every executor | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1b2.6](sase-1b2.6.md) | Step channel, stitch steps, and bounded live output | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1b2.7](sase-1b2.7.md) | Python mirror and Agent model field for finalizer\_status | ✓ closed | small | 2026-09-27 | 1 | 1 |
| [sase-1b2.8](sase-1b2.8.md) | FINALIZING rows, ⊛ chips, header chip, and Reply receipts behind ace\_final\_deck | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [sase-1b2.9](sase-1b2.9.md) | DeckSpec registry and explicit per-deck dispatch | ✓ closed | medium | 2026-09-27 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1b2: Finalizers on the Agents tab - FINALIZING rows, Reply receipts, and the ⊛ FINAL deck [closed]"]
    n1["sase-1b2.1: finalizer_status summary field on the Rust agent-scan wire [closed]"]
    n2["sase-1b2.10: Per-deck sticky preferred cards [closed]"]
    n3["sase-1b2.11: A generic card-document view and block host beyond Main [closed]"]
    n4["sase-1b2.12: Python run-view facade, artifact collector, and end-to-end proof [closed]"]
    n5["sase-1b2.13: Read-only sase final status run view [closed]"]
    n6["sase-1b2.14: Register the ⊛ FINAL deck with its loader, availability, and chrome [closed]"]
    n7["sase-1b2.15: The Overview card [closed]"]
    n8["sase-1b2.16: Generic instance cards with commit and command enrichers [closed]"]
    n9["sase-1b2.17: One card block per run on session containers [closed]"]
    n10["sase-1b2.18: Live tails, following, and the 1 Hz tick for the selected agent [closed]"]
    n11["sase-1b2.19: Remove the flag, add goldens, inspect live, and bench [closed]"]
    n12["sase-1b2.2: FinalizerNodeView projection - decoders, precedence, and selection [closed]"]
    n13["sase-1b2.20: User and plugin-author docs for finalizer visibility [closed]"]
    n14["sase-1b2.3: FinalizerNodeView detail - attempts, operations, evidence, and runs [closed]"]
    n15["sase-1b2.4: Controller progress journal, handoff skips, and the row summary writer [closed]"]
    n16["sase-1b2.5: One uniform operation record across every executor [closed]"]
    n17["sase-1b2.6: Step channel, stitch steps, and bounded live output [closed]"]
    n18["sase-1b2.7: Python mirror and Agent model field for finalizer_status [closed]"]
    n19["sase-1b2.8: FINALIZING rows, ⊛ chips, header chip, and Reply receipts behind ace_final_deck [closed]"]
    n20["sase-1b2.9: DeckSpec registry and explicit per-deck dispatch [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n0 --> n12
    n0 --> n13
    n0 --> n14
    n0 --> n15
    n0 --> n16
    n0 --> n17
    n0 --> n18
    n0 --> n19
    n0 --> n20
    n1 -.-> n18
    n2 -.-> n6
    n3 -.-> n6
    n4 -.-> n5
    n4 -.-> n6
    n5 -.-> n11
    n6 -.-> n7
    n6 -.-> n8
    n7 -.-> n9
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n11
    n11 -.-> n13
    n12 -.-> n14
    n14 -.-> n4
    n15 -.-> n16
    n15 -.-> n19
    n16 -.-> n17
    n17 -.-> n4
    n18 -.-> n4
    n18 -.-> n19
    n19 -.-> n6
    n20 -.-> n2
    n20 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1b2.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.1/README.md) | [sase-1b2.1](sase-1b2.1.md) | 1 |
| [bbugyi200.athena.sase-1b2.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.10/README.md) | [sase-1b2.10](sase-1b2.10.md) | 1 |
| [bbugyi200.athena.sase-1b2.11](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1b2.11.md) | [sase-1b2.11](sase-1b2.11.md) | 1 |
| [bbugyi200.athena.sase-1b2.12](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.12/README.md) | [sase-1b2.12](sase-1b2.12.md) | 1 |
| [bbugyi200.athena.sase-1b2.13](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1b2.13.md) | [sase-1b2.13](sase-1b2.13.md) | 1 |
| [bbugyi200.athena.sase-1b2.14](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1b2.14.md) | [sase-1b2.14](sase-1b2.14.md) | 1 |
| [bbugyi200.athena.sase-1b2.15](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1b2.15.md) | [sase-1b2.15](sase-1b2.15.md) | 1 |
| [bbugyi200.athena.sase-1b2.16](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.16/README.md) | [sase-1b2.16](sase-1b2.16.md) | 1 |
| [bbugyi200.athena.sase-1b2.17](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.17/README.md) | [sase-1b2.17](sase-1b2.17.md) | 1 |
| [bbugyi200.athena.sase-1b2.18](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.18/README.md) | [sase-1b2.18](sase-1b2.18.md) | 1 |
| [bbugyi200.athena.sase-1b2.19](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.19/README.md) | [sase-1b2.19](sase-1b2.19.md) | 1 |
| [bbugyi200.athena.sase-1b2.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.2/README.md) | [sase-1b2.2](sase-1b2.2.md) | 1 |
| [bbugyi200.athena.sase-1b2.20](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1b2.20.md) | [sase-1b2.20](sase-1b2.20.md) | 1 |
| [bbugyi200.athena.sase-1b2.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.3/README.md) | [sase-1b2.3](sase-1b2.3.md) | 1 |
| [bbugyi200.athena.sase-1b2.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.4/README.md) | [sase-1b2.4](sase-1b2.4.md) | 1 |
| [bbugyi200.athena.sase-1b2.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.5/README.md) | [sase-1b2.5](sase-1b2.5.md) | 1 |
| [bbugyi200.athena.sase-1b2.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.6/README.md) | [sase-1b2.6](sase-1b2.6.md) | 1 |
| [bbugyi200.athena.sase-1b2.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1b2.7.md) | [sase-1b2.7](sase-1b2.7.md) | 1 |
| [bbugyi200.athena.sase-1b2.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.8/README.md) | [sase-1b2.8](sase-1b2.8.md) | 1 |
| [bbugyi200.athena.sase-1b2.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.9/README.md) | [sase-1b2.9](sase-1b2.9.md) | 1 |
| [bbugyi200.athena.sase-1b2.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.land/README.md) | [sase-1b2](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@f4f2e96`](https://github.com/sase-org/sase-core/commit/f4f2e96a2e9ee1fdfffa8cbf935d6c77e61bc8ca) | feat(agent-scan): add tolerant finalizer\_status summary to scan wire | [sase-1b2.1](sase-1b2.1.md) | 2026-09-27 06:13:01 EDT |
| sase | [`beb1db0`](https://github.com/sase-org/sase/commit/beb1db054d46ae1ef9ca4b1d0141216e5e6a60be) | feat(finalizers): add controller progress journal and row summary writer | [sase-1b2.4](sase-1b2.4.md) | 2026-09-27 06:15:29 EDT |
| sase-core | [`sase-core@f52fa7c`](https://github.com/sase-org/sase-core/commit/f52fa7c547d12e44a40e195ca393ac30df97a1e7) | feat(finalizer): implement core-run-view-model run\_view module | [sase-1b2.2](sase-1b2.2.md) | 2026-09-27 06:30:01 EDT |
| sase | [`88fee8c`](https://github.com/sase-org/sase/commit/88fee8ce3d9662bd8f120a990a4aced08164822e) | refactor(ace-tui): centralize deck definitions in DeckSpec record | [sase-1b2.9](sase-1b2.9.md) | 2026-09-27 06:41:19 EDT |
| sase | [`d3493f7`](https://github.com/sase-org/sase/commit/d3493f71ae745a83c3dfdf22d4e4c055357a77e1) | feat(finalizers): uniform schema-v1 operation records across executors | [sase-1b2.5](sase-1b2.5.md) | 2026-09-27 06:49:50 EDT |
| sase | [`988af8f`](https://github.com/sase-org/sase/commit/988af8f3bb640bb8d47054998c679aab12e4dc96) | feat(tui): mirror finalizer\_status in Python scan wire and agent model (sase-1b2.7) | [sase-1b2.7](sase-1b2.7.md) | 2026-09-27 06:53:17 EDT |
| sase | [`93e61a0`](https://github.com/sase-org/sase/commit/93e61a07b14a345f980020f3053118e7363a4b1e) | feat(ace-tui): per-deck sticky preferred cards | [sase-1b2.10](sase-1b2.10.md) | 2026-09-27 07:11:15 EDT |
| sase-core | [`sase-core@e53d7a5`](https://github.com/sase-org/sase-core/commit/e53d7a5d34b5677d56380d07ce51fbbfdbe5c1ce) | feat(finalizer): implement core-run-view-detail projection content | [sase-1b2.3](sase-1b2.3.md) | 2026-09-27 07:12:39 EDT |
| sase | [`5dac334`](https://github.com/sase-org/sase/commit/5dac33451a4d36c224491fd1b42a78413f7fc845) | feat(ace-tui): FINALIZING rows, finalizer chips, header chip, and Reply receipts (sase-1b2.8) | [sase-1b2.8](sase-1b2.8.md) | 2026-09-27 07:23:34 EDT |
| sase | [`7b20f4c`](https://github.com/sase-org/sase/commit/7b20f4c1c2d54215af4da1b2aacc7da7747262bb) | feat(finalizers): add step channel and bounded live sink | [sase-1b2.6](sase-1b2.6.md) | 2026-09-27 07:42:14 EDT |
| sase | [`65c016a`](https://github.com/sase-org/sase/commit/65c016a8973dccf28ee71f17f004fdd3f3bde566) | feat(finalizers): add run-view adapter over core detail binding | [sase-1b2.12](sase-1b2.12.md) | 2026-09-27 08:26:55 EDT |
| sase | [`6702105`](https://github.com/sase-org/sase/commit/6702105da8198cc71b4e0a07158d9a52f9e6934e) | fix(ace-tui): clear phase-owned symvision failures from card-document-view extraction | [sase-1b2.11](sase-1b2.11.md) | 2026-09-27 08:42:35 EDT |
| sase | [`a0b25ee`](https://github.com/sase-org/sase/commit/a0b25eea567fe4941be3476d14d647a317d1ea25) | feat(final): add read-only sase final status run view | [sase-1b2.13](sase-1b2.13.md) | 2026-09-27 09:17:37 EDT |
| sase | [`482ec80`](https://github.com/sase-org/sase/commit/482ec80ff9ed08299989c5ac529697fe393d0eee) | feat(ace-tui): register FINAL deck shell with loader, availability, and chrome | [sase-1b2.14](sase-1b2.14.md) | 2026-09-27 09:46:07 EDT |
| sase | [`6ad0539`](https://github.com/sase-org/sase/commit/6ad0539cfc5b337c87927b8e0779ef9de8631ce9) | feat(ace-tui): generic FINAL instance cards with commit and command enrichers | [sase-1b2.16](sase-1b2.16.md) | 2026-09-27 10:20:13 EDT |
| sase | [`e75840b`](https://github.com/sase-org/sase/commit/e75840b0c9f665a7b22b6bbd2a107f17e63df89d) | feat(final-deck): add Overview card widget with document deck and tests | [sase-1b2.15](sase-1b2.15.md) | 2026-09-27 10:46:48 EDT |
| sase | [`01994b5`](https://github.com/sase-org/sase/commit/01994b5299f28f6076de73ae17dd0f41985085bd) | feat(final-deck): one card block per run on session containers | [sase-1b2.17](sase-1b2.17.md) | 2026-09-27 11:19:32 EDT |
| sase | [`ed0b66f`](https://github.com/sase-org/sase/commit/ed0b66f7b8e02100edbb351d7912f8425ee34cf8) | feat(final-deck): add gated 1 Hz live tail for actively-finalizing nodes | [sase-1b2.18](sase-1b2.18.md) | 2026-09-27 12:27:48 EDT |
| sase | [`2d8f2f0`](https://github.com/sase-org/sase/commit/2d8f2f0566c876b347c06e6ffb53b8afa20e930b) | feat(ace): remove ace\_final\_deck flag and ship FINAL deck always-on | [sase-1b2.19](sase-1b2.19.md) | 2026-09-27 16:16:16 EDT |
| sase | [`5a60113`](https://github.com/sase-org/sase/commit/5a60113e1c584955c1859a86ca808ac98a79a044) | docs(agents-tab): document FINAL deck, FINALIZING rows, receipts and finalizer keys | [sase-1b2.20](sase-1b2.20.md) | 2026-09-27 17:14:23 EDT |
| sase | [`57b5074`](https://github.com/sase-org/sase/commit/57b507487e7a447d66228d01c122df362230a2f6) | fix(final-deck): land sase-1b2 - configured-tz clocks, turn wording, triage-loop bench | [sase-1b2](README.md) | 2026-09-27 20:23:25 EDT |
| sase--plans | [`sase--plans@b06efa0`](https://github.com/sase-org/sase--plans/commit/b06efa0a313612b6155830a34f53d5f8bd10292b) | chore(plans): mark agents\_tab\_final\_deck done after sase-1b2 landed | [sase-1b2](README.md) | 2026-09-27 20:35:05 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1c][1] | Mapping sase-1b2 phase dependency graph for value report | 1 |
| read-by | [agent:research.2s.cld][2] | Check whether this in-flight epic overlaps Goals seams (finalizers, notifications, FINAL deck, tabs/grouping) | 1 |
| read-by | [agent:research.2s.final][3] | Verify status of epic cited in Goals epic-split reports | 2 |
| read-by | [agent:research.2t.final][4] | Check status of epics that gate or overlap sase tool TUI surfaces (E5) for the consolidated research sequencing | 1 |
| read-by | [agent:sase-1ah.8.4.land][5] | Check whether the epic is active for routing a symvision failure | 1 |
| read-by | [agent:sase-1b1.8.4.land][6] | Need whether sase-1b2 already closed so the R1 follow-up owner is settled | 2 |
| read-by | [agent:sase-1b2.10][7] | epic notes for shared rules | 1 |
| read-by | [agent:sase-1b2.16][8] | parent epic scope for phase sase-1b2.16 | 1 |
| read-by | [agent:sase-1b2.19][9] | Need shared rules in epic notes for cutover | 2 |
| read-by | [agent:sase-1b2.9][10] | Need parent epic context for deck-spec-registry phase | 1 |
| read-by | [agent:sase-1b2.land][11] | Need the epic scope, children, and linked plan file | 2 |
| read-by | [agent:sase-1b6.land][12] | Check whether the finalizer epic is active and causally tied to new clippy denies in finalizer/run_view/decode | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1c/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2s.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2s.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2t.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.8.4.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b1.8.4.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.10/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.16/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.19/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.9/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.land/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b6.land/README.md

<!-- sase:referenced-by:end -->
