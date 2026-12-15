# Bead: sase-1ln — Agents Main deck: a same-subject background re-delivery clamps scroll and steals the user's Reply selection back to Context

[Bead Pages](../README.md) / sase-1ln

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1lh.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.land.md) · **Size:** medium
**Created:** 2026-10-16 16:31:08 EDT · **Closed:** 2026-11-17 11:04:39 EST

## Description

While a user reads a Reply card in the Agents tab Main deck, a background same-subject Main re-delivery can steal their selection. Root-caused by phase sase-1lh.2 (epic sase-1lh, note #1 and PROPOSED FOLLOW-UP note #4) while fixing the CI-only readiness timeout in test_renamed_generic_agent_session_root_png_snapshot.

Mechanism: after the user moves to the Reply card, a post-landing Main re-delivery for the same subject re-renders the spread and clamps scroll_y to 0. The scroll watcher then derives "context" as the active card from the clamped position and overwrites the stored selection (`main_active=context`, `view_active=reply`). The user's Reply view jumps back to Context with no input.

Commit 2e94255b21 only hardened the visual test helper (`tests/ace/tui/visual/_ace_agents_png_snapshot_helpers.py` now re-drives Reply after a steal). App behavior is unchanged. `tests/ace/tui/test_main_deck_reply_steal_recovery.py` reproduces the steal through the real scroll watcher, but it asserts the buggy state as a precondition (`_main_active_card == "context"`), so it must be rewritten when this is fixed. The helper's re-drive should become unnecessary once the app is fixed.

Fix direction: a parked-reader guard. A same-subject re-delivery, or a scroll clamp it causes, must not move the stored Main selection or scroll while the user has parked on a card. Only explicit navigation should change it. Keep tui_perf rules in mind: the re-delivery path is hot.

---

\## Bug

- **Location:** `Agents tab Main deck scroll watcher / same-subject Main re-delivery path (src/sase/ace/tui); repro test tests/ace/tui/test_main_deck_reply_steal_recovery.py`

.venv/bin/pytest tests/ace/tui/test_main_deck_reply_steal_recovery.py reproduces the steal (it currently asserts the stolen state main_active=context while view_active=reply as a precondition).

A user reading Reply is yanked back to Context with no input whenever a re-delivery lands; it also caused 7 of 10 CI visual-test timeouts before the helper workaround.

## Notes

[2026-10-24T12:53:04Z · sase-1nn.8.4.land] SUPPLEMENTARY CAPTURE EVIDENCE from sase-1nn.8.4.1 note 3 and independent land audit: renamed-generic-session PNG needed recapture in local full visual ToolRun 6c6c6de53bcc53f90d06269cd485fd53; Full CI 40077730487 at dc2cc11324 matched on attempt 3, and 40085700689 same SHA matched on attempt 2. These logs do not themselves prove the precise same-subject scroll-steal mechanism, so this is related evidence rather than a new +1 reproduction. Active sase-1jz.3 already owns this node readiness and has been notified. No golden changes. Evidence file:explicit:c12008cebe29a875c6afb8fe.

[2026-11-17T16:04:39Z · 1dg] Backlog triage: fixed by 92fc89d83f (2026-11-07) "fix(ace): keep a parked Main Reply through same-subject re-delivery" (adds decks/delivery_hold.py; cites sase-1ln).

## +1 Evidence

> **+1** by `99` · 2026-10-20 09:04:48 EDT
> **Observed since:** 2026-10-20 07:49:21 EDT
>
> Independent reproduction on current tree: the targeted visual runner failed tests/ace/tui/visual/test_ace_png_snapshots_agents_deck_blocks.py::test_agents_deck_blocks_spread_deck_sticky_png_snapshot three times (initial run plus serial retries), timing out after the Main spread loaded while waiting for spread_active_card() == 'reply'. This node has no split action and reproduces the same Main spread Reply landing/selection symptom described here; no golden files changed.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ln: Agents Main deck: a same-subject background re-delivery clamps scroll and steals the user's Reply selection back to Context [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:99--5][1] | Compare this existing task with the failed just check nodes from the deck-focus verification | 1 |
| read-by | [agent:sase-1nn.8.4.1--1][2] | Need whether renamed generic session visual flake already has an owner | 1 |
| read-by | [agent:sase-1o5.land][3] | Triage sase-1o5 child follow-ups against existing tracking beads | 1 |
| read-by | [agent:sase-1r2.6--1][4] | judge whether renamed_session_root CI drift is the known tracked flake | 1 |
| read-by | [agent:sase-1rq.2.1.5.1.2][5] | Tracked defect for this phase | 1 |
| read-by | [agent:sase-1rq.2.1.5.1.land][6] | Check whether FINAL/RECORD proposal duplicates the Main-only task | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.99.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nn.8.4.1.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1o5.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1r2.6.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rq.2.1.5.1.2/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rq.2.1.5.1.land/README.md

<!-- sase:referenced-by:end -->
