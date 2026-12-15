# Bead: sase-1g8 — test\_midword\_peek\_reveals\_then\_finishes\_word fails under parallel check, passes in isolation

[Bead Pages](../README.md) / sase-1g8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.50--f` · **Size:** large
**Created:** 2026-10-04 19:17:21 EDT · **Closed:** 2026-10-26 13:59:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1fy][1] | Same prompt-bar xdist lane; that node is FrontmatterPanel NoMatches, this one is next-word peek visibility |
| related | [bead:sase-1l7][2] | Both cover next-word peek timing, but this is premature insertion before reveal rather than failed midword visibility; root equivalence is unproved. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1fy/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1l7/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/widgets/test_prompt_next_word_midword.py::test_midword_peek_reveals_then_finishes_word`
- **Repro:** `just check` (escalated scoped lane, 4 workers)

Failed once under the escalated parallel `just check` lane and passed immediately in isolation on the same tree.

\## Fail

- Monitor `xfyfm84tghpp`, tool run `b82a98cbdbc8be18267511971c754094`, 2026-10-04T22:33:46Z–23:07:45Z.
- Tree: master `06a9cc7cf9` plus local restart-wait WIP (update_restart / proc observer / pending-launch; no PromptTextArea changes).
- Lane: `just test-scoped` escalated (rules: context-baseline-missing, contract-set-always, no-baseline-depth-boost, serial-budget-exceeded); 4 workers, 13042 items.
- Assertion: `assert False is True` after `pilot.press("e")` / `ctrl+t` while checking `_next_word_peek_pending()` or `_next_word_peek_visible()`.
- Triage class: NEW; no owner.

\## Pass

- Isolated rerun on the same tree: `tests/ace/tui/widgets/test_prompt_next_word_midword.py::test_midword_peek_reveals_then_finishes_word` passed in 0.47s (together with two other nodes, 3 passed in 11.65s).

\## Notes

Restart-wait work does not touch next-word prediction. This looks like a load-sensitive prompt-bar timing race, not a deterministic product failure.

---

\## Flake report

- **Test:** `tests/ace/tui/widgets/test_prompt_next_word_midword.py::test_midword_peek_reveals_then_finishes_word`
- **Repro:** `just check`

Failed once in just check monitor xfyfm84tghpp / tool run b82a98cbdbc8be18267511971c754094 (4 workers, 13042 items): AssertionError assert False is True. Isolated rerun on the same tree passed in 0.47s. Fail rate 1/2 observed (1 parallel fail, 1 serial pass). Serial isolation does not reproduce.

## Notes

[2026-10-26T17:59:16Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. f27d630c82 (10-18) adds _hold_reveal_beat (NEXT_WORD_REVEAL_DELAY_MS=60s) to this test so the wall-clock reveal cannot clear _next_word_peek_pending() before the assertion, the exact 'assert False is True' MG failure of 10-09.

## +1 Evidence

> **+1** by `sase-1io.7.land` · 2026-10-09 14:36:26 EDT
> **Observed since:** 2026-10-09 14:20:37 EDT
>
> Independent CI reproduction (proposed by phase sase-1io.7.5, recorded by its land agent sase-1io.7.land): Master Gate run 37964865185, job 'test (3)' (113936789323) at f0c732e70d failed tests/ace/tui/widgets/test_prompt_next_word_midword.py::test_midword_peek_reveals_then_finishes_word with 'AssertionError: assert False is True' where False = PromptTextArea._next_word_peek_pending(). The same file passed locally twice (23 passed each) for sase-1io.7.5, and the next tip Master Gate runs passed it. Impact: it intermittently reddens a Master Gate shard, which the sase 0.18.0 release (epic sase-1io.7) needs green.

## Lineage

```mermaid
flowchart TD
    n0["sase-1g8: test_midword_peek_reveals_then_finishes_word fails under parallel check, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1mk.7][1] | Need related next-word peek flake to check shared root | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1mk.7/README.md

<!-- sase:referenced-by:end -->
