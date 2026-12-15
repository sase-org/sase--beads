# Bead: sase-18n — Narrow top-bar usage PNG tests time out in wait\_for\_startup on clean HEAD

[Bead Pages](../README.md) / sase-18n

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +7
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ru](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ru.md) · **Size:** large
**Created:** 2026-09-24 21:27:03 EDT · **Closed:** 2026-10-01 13:27:53 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1dt][1] | Same visual-harness wait-for-render timeout pattern under shared-host load |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1dt/README.md

<!-- sase:links:end -->

## Description

Both narrow top-bar usage PNG tests fail on a clean HEAD worktree (55936f429, no local diff), reproduced twice (a focused 6-worker run and a full 13-worker `just fix-tui-screenshots` run), and the sase-17d.10.1 land agent recorded the same timeouts on both the cutover and no-cutover trees.

- `tests/ace/tui/visual/test_ace_png_snapshots_provider_usage_indicator.py::test_top_bar_usage_attention_narrow_png_snapshot`
- `tests/ace/tui/visual/test_ace_png_snapshots_provider_usage_indicator_states.py::test_top_bar_usage_badges_crowded_narrow_png_snapshot`

Both time out in `wait_for_startup` at the narrow terminal size, so `fix-tui-screenshots` skips them after 3 attempts and the run ends `partial`, which also blocks stale-golden removal in a full update run.

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_provider_usage_indicator.py::test_top_bar_usage_attention_narrow_png_snapshot`

Fails on every attempt: three recover attempts in the full lane, plus two independent clean-HEAD runs; same result on the cutover and no-cutover trees per the sase-17d.10.1 land agent. Companion node: tests/ace/tui/visual/test_ace_png_snapshots_provider_usage_indicator_states.py::test_top_bar_usage_badges_crowded_narrow_png_snapshot.

## Notes

[2026-10-01T17:27:53Z · 0uw] Verified: just test-visual on provider-usage suites reports check clean; wait_for_startup compares badge body without inbox group label; two goldens refreshed.

## +1 Evidence

> **+1** by `sase-17m.5.1.land` · 2026-09-25 04:32:09 EDT
> **Observed since:** 2026-09-25 04:11:18 EDT
>
> Proposed by sase-17m.5.1.5 note #2 (epic sase-17m.5.1 land): its full just fix-tui-screenshots run again lost the provider_usage attention/crowded narrow top-bar PNG tests to 30s convergence timeouts (zero pixel drift), reproducing identically on the clean base tree; not caused by the agent-session rename.

> **+1** by `sase-17x.13.land` · 2026-09-25 08:29:49 EDT
> **Observed since:** 2026-09-25 06:59:04 EDT
>
> Independent repro by sase-17x.13.land at master ea130c678 (2026-09-25): a targeted just test-visual run of both narrow nodes failed deterministically (wait_for() timed out after 15.0s, 3 failed in 29s together with sase-18y's node), and the full visual check at ea130c678 failed the same two nodes; zero relation to the Command Line epic.

> **+1** by `0rv.w0--1` · 2026-09-25 10:29:24 EDT
> **Observed since:** 2026-09-25 10:03:07 EDT
>
> Independent reproduction on a clean detached worktree of origin/master f648e88e4 (no local diff): both test_top_bar_usage_attention_narrow_png_snapshot and test_top_bar_usage_badges_crowded_narrow_png_snapshot fail deterministically with wait_for() timed out after 15.0s in wait_for_startup at the 80x24 size (also reproduced earlier at 15fa5cd79, 3/3 attempts under just fix-tui-screenshots). Found while verifying the collapsed-header XPROMPT card change; it leaves fix-tui-screenshots partial with these goldens un-refreshable.

> **+1** by `sase-17d.12.land` · 2026-09-25 19:45:51 EDT
> **Observed since:** 2026-09-25 19:30:47 EDT
>
> Proposed by sase-17d.12.2 notes #1, #2, and #8 (spread-inspection landing). Full just fix-tui-screenshots --check on 2026-09-25 failed test_top_bar_usage_attention_narrow and test_top_bar_usage_badges_crowded_narrow with wait_for_startup 15s timeouts. The phase recorded the same timeouts in isolation and on a clean base tree. Not caused by the Files spread probe or Ctrl+J separator scroll. Land agent sase-17d.12.land did not re-run the visual suite.

> **+1** by `sase-1ab.land` · 2026-09-27 08:35:12 EDT
> **Observed since:** 2026-09-27 07:55:21 EDT
>
> sase-1ab land agent: sase-1ab.4 note #3 item 3 reproduced both narrow top-bar usage PNG tests timing out in wait_for_startup (rejected/disabled provider projection) during turn-rename visual verification; the usage/startup path was untouched by that phase.

> **+1** by `sase-1b1.4` · 2026-09-27 14:48:46 EDT
> **Observed since:** 2026-09-27 13:35:12 EDT
>
> sase-1b1.4 note #4 (deck-view chrome phase, 2026-09-27): top_bar_usage_attention_narrow and top_bar_usage_badges_crowded_narrow timed out in wait_for during the phase's visual runs. The failures were identical on the stash-verified clean base tree, and the phase touched no top-bar code.

> **+1** by `sase-1b2.land` · 2026-09-27 18:26:13 EDT
> **Observed since:** 2026-09-27 17:18:33 EDT
>
> Independent repro by sase-1b2.land on master c78eb3805: fix_tui_screenshots --check fails test_top_bar_usage_attention_narrow_png_snapshot and test_top_bar_usage_badges_crowded_narrow_png_snapshot (23 sibling visual nodes in the same files pass). Proposed by sase-1b2.19 note #3 (epic sase-1b2) as clean-base failures; unrelated to the FINAL deck.

## Lineage

```mermaid
flowchart TD
    n0["sase-18n: Narrow top-bar usage PNG tests time out in wait_for_startup on clean HEAD [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-17d.12.land][1] | Need the candidate report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17d.12.land/README.md

<!-- sase:referenced-by:end -->
