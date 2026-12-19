# Bead: sase-1zz.6.4.1 — Repair the two reproducible Master Gate failures

[Bead Pages](../README.md) / [sase-1zz.6.4](sase-1zz.6.4.md) / sase-1zz.6.4.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zz.6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.6.land.md) · **Assignee:** `sase-1zz.6.4.1` · **Size:** medium
**Created:** 2026-12-19 00:27:00 EST · **Closed:** 2026-12-19 00:52:06 EST
**Plan:** [202612/qualify\_and\_ship\_sase\_0\_19\_1.md](https://github.com/sase-org/sase--plans/blob/main/202612/qualify_and_ship_sase_0_19_1.md)

## Description

unblock-master: integrate any outstanding test splits and snippet worker inventory correction with the existing owners and verify the affected tests and lint locally before host completion.

## Notes

[2026-12-19T05:52:06Z · sase-1zz.6.4.1] Recorded ownership notes on sase-20n and dev-q.3.1; checked origin/master (d16f517c08). Registered snippet.apply_retry in src/sase/ace/tui/_proc_producer_sites_actions.py and updated tests/ace/tui/test_proc_producer_inventory.py (63 -> 64). Split tests/ace/tui/test_legend_tui_review_and_panes.py (511 lines) into test_legend_tui_panes.py (563 lines) and _legend_tui_review_helpers.py (44 lines); split tests/agents_sync/test_publication_replay_recovery.py (427 lines) into test_publication_replay_recovery_research.py (606 lines) and _publication_replay_recovery_helpers.py (482 lines). Verified sase bead epic-symbols (none), just toobig (exit 0), focused pytest (95 passed), and sase tool run check (882951818de9594d20256374ccc1e32e, VERDICT pass, exit 0).

## Dependencies

- **Blocks:** [sase-1zz.6.4.2](sase-1zz.6.4.2.md) ◐ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zz.6.4.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.6.4.1/README.md) | [sase-1zz.6.4.1](sase-1zz.6.4.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`33088cb`](https://github.com/sase-org/sase/commit/33088cb5ba6871b3f98389f0d5ba46778badb3e4) | fix(tests,tui): register snippet.apply\_retry and split oversized tests | [sase-1zz.6.4.1](sase-1zz.6.4.1.md) | 2026-12-19 00:53:38 EST |
