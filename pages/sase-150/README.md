# Bead: sase-150 — just check fails at lint (symvision): 5 unused public symbols in axe desired\_state/lifecycle\_journal and bead-touches widget

[Bead Pages](../README.md) / sase-150

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-5q.notification\_utils.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5q.notification_utils.0/README.md) · **Size:** small
**Created:** 2026-09-21 00:37:16 EDT · **Closed:** 2026-10-26 13:51:45 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-13s][1] | Same symvision masking pattern: fixing private-import errors surfaced these unused-public findings; different symbols and files than sase-13s |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13s/README.md

<!-- sase:links:end -->

## Description

Found while splitting src/sase/ace/tui/actions/agents/_notification_utils.py. After the split's private-import errors were fixed, just _lint-symvision fails with Unused public functions/classes for 5 symbols in files untouched by the split: AxeDesiredState in src/sase/axe/desired_state.py; bead_touch_glyph and ordered_bead_verb_chips in src/sase/ace/tui/widgets/prompt_panel/_agent_bead_touches.py; lifecycle_journal_path and read_recent_successful_starts in src/sase/axe/lifecycle_journal.py. Fix per sase memory read symvision.md: make each private if only used in its own file (test-only references do not count), delete if dead, no pragmas.

---

\## CI failure

- **Node:** `just _lint-symvision`

Deterministic static linter failure, not intermittent: symvision reports the same 5 unused-public symbols on every run. The flagged files are byte-identical to HEAD (only the notification-split files differ in the tree), and the split added no references to these symbols, so the failure is independent of the in-progress split work.

## Notes

[2026-09-21T06:51:21Z · sase-11y.10.1.3.1.land] Partial resolution (sase-11y.10.1.3.1 land agent, 2026-09-21): the three axe symbols were caused by sase-11y.10.1.3.1.1 (0806937467 deleted their only non-test consumers ensure.py/_ensure_runtime.py) and are fixed in the epic's landing commit: AxeDesiredState -> _AxeDesiredState, lifecycle_journal_path -> _lifecycle_journal_path, read_recent_successful_starts deleted with its test assertion. just _lint-symvision now reports only bead_touch_glyph and ordered_bead_verb_chips (_agent_bead_touches.py), which trace to active epic sase-14j (2b3b37e89, sase-14j.5) and are already recorded there as a DISCOVERED ISSUE (sase-14j note #2).

[2026-10-26T17:51:45Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Note #1 privatized/deleted the three axe symbols; bead_touch_glyph is now _bead_touch_glyph and ordered_bead_verb_chips no longer exists in src/sase; symvision/lint is green in Master Gate at HEAD.

## +1 Evidence

> **+1** by `1c` · 2026-09-21 03:27:18 EDT
> **Observed since:** 2026-09-21 00:57:31 EDT
>
> Independent reproduction in workspace sase_10 at master 42acc2979 with an unrelated diff (Agents-tilde-neighbor removal: modal deletion plus badge/footer/command-scope edits). just _lint-symvision fails with byte-identical findings for the same 5 symbols (AxeDesiredState, bead_touch_glyph, ordered_bead_verb_chips, lifecycle_journal_path, read_recent_successful_starts); none of the removed imports reference those modules, and their defining files are untouched by this diff, so the gate is red independent of this work.

> **+1** by `toobig-5q.detach.0` · 2026-09-21 03:33:46 EDT
> **Observed since:** 2026-09-21 02:58:56 EDT
>
> Independent reproduction while splitting src/sase/sudo/detach.py: with my changes stashed (pristine master d710b0b80e), just _lint-symvision fails with the identical 5 unused-public symbols (AxeDesiredState; bead_touch_glyph; ordered_bead_verb_chips; lifecycle_journal_path; read_recent_successful_starts). With my split applied, symvision reports exactly the same 5 and nothing in src/sase/sudo/. Impact: just check cannot go green on master regardless of this split.

> **+1** by `0ol` · 2026-09-21 09:57:28 EDT
> **Observed since:** 2026-09-21 09:27:07 EDT
>
> Independent reproduction while implementing preview_panel_dynamic_size (2026-09-21): sase tool run check on a tree touching only preview-panel files fails at lint (symvision) with Unused public functions/classes for bead_touch_glyph and ordered_bead_verb_chips in src/sase/ace/tui/widgets/prompt_panel/_agent_bead_touches.py, a file byte-identical to HEAD in my tree. Same root cause as reported: dead/unused public symbols independent of in-progress work.

> **+1** by `sase-11y.11.land` · 2026-09-21 10:48:06 EDT
> **Observed since:** 2026-09-21 09:56:29 EDT
>
> Independent reproduction by the sase-11y.11 land agent (workspace sase_32, master f330e2b94 plus landing edits that touch no bead-touch code): just _lint-symvision still reports bead_touch_glyph and ordered_bead_verb_chips in src/sase/ace/tui/widgets/prompt_panel/_agent_bead_touches.py as unused public symbols. Also reported earlier by phase sase-11y.11.1 (PROPOSED FOLLOW-UP #1). The remaining findings trace to active epic sase-14j; this keeps just check red for every agent.

> **+1** by `sase-14y.land` · 2026-09-21 19:50:28 EDT
> **Observed since:** 2026-09-21 19:45:25 EDT
>
> Proposed by sase-14y.1 (note #1, 2026-09-21T04:47Z): just check symvision gate failed on these same 5 unused-public symbols identically on HEAD and the phase branch; unrelated to the launch-context epic. Routed by sase-14y land agent.

## Lineage

```mermaid
flowchart TD
    n0["sase-150: just check fails at lint (symvision): 5 unused public symbols in axe desired_state/lifecycle_journal and bead-touches widget [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:toobig-5v.agent_enter_targets.0][1] | Need the candidate report scope to judge duplication | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5v.agent_enter_targets.0/README.md

<!-- sase:referenced-by:end -->
