# Bead: sase-21n.2 — Session-container responsive sections and pending-gate callout

[Bead Pages](../README.md) / [sase-21n](README.md) / sase-21n.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7b.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7b.plan.md) · **Assignee:** `sase-21n.2` · **Size:** small
**Created:** 2026-12-19 15:02:04 EST · **Closed:** 2026-12-19 18:34:05 EST
**Plan:** [202612/main\_deck\_fast\_plans\_and\_decisions.md](https://github.com/sase-org/sase--plans/blob/main/202612/main_deck_fast_plans_and_decisions.md)

## Description

session-presentation: Preserve `ResponsivePlanSection`, `ResponsiveBeadSection`, and `ResponsiveBeadTouchesSection` in `responsive_ranges` on expanded session containers while keeping fold anchors intact, fix missing trailing decision newlines in logical text, add the compact zero-I/O `PENDING GATE` callout in `Context`, apply the decided secondary-context fold policy, and add rendering unit tests.

## Notes

[2026-12-19T23:33:48Z · sase-21n.2] PROPOSED FOLLOW-UP: just check UNKNOWN lint (symvision) sase-bob URI pragmas for BeadBindingError/BeadBindingConflictError/BindTurnBeadResult/bind_turn_bead/launch_proc_status reproduce identically on clean master — already tracked by sase-20b

[2026-12-19T23:33:50Z · sase-21n.2] PROPOSED FOLLOW-UP: tests/ace/tui/widgets/test_prompt_jinja_menu.py::test_in_tag_precedence_over_placeholder_and_at fails identically on clean master (`{{ a < b` becomes `{{ a < bead_id`); unrelated to session presentation

[2026-12-19T23:34:05Z · sase-21n.2] Session-container PLAN/BEAD/ARTIFACTS register body-only responsive ranges with include_header=False; collapsed/resolving skip ranges; Goal wraps at width 32; decisions indent two spaces and keep a trailing newline so ▾ ARTIFACTS starts on its own line; AGENT_SESSION_FOLD_SCALE[0] stays EXPANDED; compact PENDING GATE is custom/sudo/launch only, zero-I/O, fold-aware, ahead of SASE CONTEXT, and gone once settled. 24 targeted tests pass. No leftover --epic-symbol entries. just check UNKNOWN lint (symvision) and test_in_tag_precedence_over_placeholder_and_at reproduce on clean master (sase-20b and a PROPOSED FOLLOW-UP).

## Dependencies

- **Depends on:** [sase-21n.1](sase-21n.1.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [sase-21n.3](sase-21n.3.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21n.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21n.2/README.md) | [sase-21n.2](sase-21n.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`b4fe4a2`](https://github.com/sase-org/sase/commit/b4fe4a28b54caedbd471c0566119a889145e8378) | feat(ace): add session-container responsive ranges and pending-gate callout | [sase-21n.2](sase-21n.2.md) | 2026-12-19 18:36:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21n.2][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21n.2/README.md

<!-- sase:referenced-by:end -->
