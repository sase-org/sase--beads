# Bead: sase-1bp — test\_no\_system\_clock\_display\_sites fails: update gear and update panel read the process clock (sase-1bd)

[Bead Pages](../README.md) / sase-1bp

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1b2.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.land/README.md) · **Size:** small
**Created:** 2026-09-27 18:29:10 EDT · **Closed:** 2026-10-26 13:54:19 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1f8][1] | sibling defect: display sites reading the process clock instead of an injectable now |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1f8/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/test_timezone_display_guard.py::test_no_system_clock_display_sites`

Confirmed true failure, not a flake: tests/test_timezone_display_guard.py::test_no_system_clock_display_sites fails deterministically on master c78eb3805 (serial, in isolation, every run). The guard is an AST scan, so the result is independent of load. The remaining violations all come from closed epic sase-1bd (update gear):

- src/sase/ace/tui/update_gear.py:80 `moment = datetime.fromtimestamp(epoch)`
- src/sase/ace/tui/update_gear.py:81 `datetime.fromtimestamp(now) if now is not None else datetime.now()` (two hits)
- src/sase/ace/tui/update_gear.py:111 `datetime.fromtimestamp(epoch).strftime("%H:%M:%S")`
- src/sase/ace/tui/update_panel_state.py:142 `datetime.fromtimestamp(failure.finished_at)`
- src/sase/ace/tui/update_panel_state.py:143 `datetime.fromtimestamp(now)`

These came from 9814d8980e (sase-1bd.1), 3786032efb (sase-1bd.3) and 21d4e12c8c (sase-1bd.4). Root cause: display and relative-age code reads the process clock and timezone instead of the configured SASE timezone. Fix: route the sites through sase.core.time. Use format_local(epoch, "%H:%M:%S") for clock text, and parse_local(...) plus local_now() for relative-age references. That is the same fix the sase-1b2 landing applied to five FINAL-deck sites in instance_card.py, overview_card.py, run_blocks.py, _agent_finalizer_receipt.py and finalizers/cli.py. Expect goldens that render the update gear's clock to shift from process-TZ (UTC in the visual fixtures) to the pinned America/New_York configured timezone; re-baseline and inspect them.

## Notes

[2026-10-26T17:54:19Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. tests/test_timezone_display_guard.py::test_no_system_clock_display_sites passes on HEAD (focused run, 3 passed with the 1bq/1by nodes), so the update_gear/update_panel_state/view_vocabulary process-clock sites are gone; Master Gate green at HEAD.

## +1 Evidence

> **+1** by `sase-1bc.6.1.land` · 2026-09-27 20:01:22 EDT
> **Observed since:** 2026-09-27 19:11:12 EDT
>
> Independent reproduction by sase-1bc.6.1.land at master 5db68f77f2: tests/test_timezone_display_guard.py::test_no_system_clock_display_sites fails deterministically in isolation, listing update_gear.py:80/81/111 and update_panel_state.py:142/143. The same run still lists the FINAL-deck sites (widgets/decks/final/instance_card.py:74, overview_card.py:164, run_blocks.py:98, prompt_panel/_agent_finalizer_receipt.py:36, finalizers/cli.py:797), so at this HEAD the sase-1b2 fix for those sites has not landed yet. Proposed as a clean-base failure by sase-1bc.6.1.2 note #5.

> **+1** by `sase-1bf.land` · 2026-09-27 22:57:49 EDT
> **Observed since:** 2026-09-27 21:24:38 EDT
>
> Independently reproduced during sase-1bf's landing full-suite check escalation (tool run db269817c4f912574f05104c4e0a6782, sase master 965248789b + this tale's 3 fixes): still fails deterministically, same update_gear.py:80/81/111 and update_panel_state.py:142/143 sites. Unrelated to sase-1bf, not fixed here.

> **+1** by `sase-1bc.6.1.6.3--1` · 2026-09-28 02:22:46 EDT
> **Observed since:** 2026-09-28 02:15:29 EDT
>
> Independent reproduction on tool run dc98c07a621b8d5776ca76e691f7f6b8 (just check / scoped pytest). test_no_system_clock_display_sites failed deterministically: update_gear.py:80/81/111, update_panel_state.py:142/143, plus an additional site src/sase/tool/view_vocabulary.py:131 datetime.fromtimestamp(settled_ts).strftime("%H:%M") from sase-1bt.3. Triage labeled KNOWN, touched=false; sase-1bc.6.1.6.3 did not edit those files.

> **+1** by `sase-1c1.8--1` · 2026-09-28 08:55:49 EDT
> **Observed since:** 2026-09-28 08:47:58 EDT
>
> Independent reproduction on tool run 2727d4d63642735e22c240559e0d6db6 (just check / scoped pytest, sase-1c1.8 workspace). test_no_system_clock_display_sites failed; triage labeled KNOWN, touched=false. This phase only edited tests/ace/tui/command_line/test_chrome_layout.py.

## Lineage

```mermaid
flowchart TD
    n0["sase-1bp: test_no_system_clock_display_sites fails: update gear and update panel read the process clock (sase-1bd) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2v.grk][1] | Map current Master Gate failures to existing CI task beads | 1 |
| read-by | [agent:sase-1c1.4--1][2] | Need whether system-clock guard tracking bead is still open | 1 |
| read-by | [agent:sase-1hf.land][3] | Check scope of the existing timezone guard task | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2v.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1c1.4.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md

<!-- sase:referenced-by:end -->
