# Bead: sase-195 — tui\_perf.md rule 12: a synchronously cleared guard flag never catches queued OptionList highlight echoes

[Bead Pages](../README.md) / sase-195

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17x.13.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-17x.13.land.md) · **Size:** small
**Created:** 2026-09-25 08:35:47 EDT · **Closed:** 2026-09-26 08:11:09 EDT

## Description

Rule 12 ("Guard programmatic widget updates") in tui_perf.md prescribes a guard flag that is
set around a programmatic `OptionList.highlighted = X` assignment and cleared synchronously in
`finally:`. For `OptionList` that guard never fires: Textual posts `OptionHighlighted` as a
queued message, so the handler runs after the `finally:` has already cleared the flag.
Phase sase-17x.13.5 (epic sase-17x.13, commit 61f88ccd6) proved this in pilot tests: the
Command Line popup's highlight echo reset `CompletionPopupState.index`, so 10 Tabs left the
index at 1. The phase replaced the flag with per-row pending-echo counts plus an
option-identity check (`CommandLinePopup._pending_echoes`, `_set_highlight`,
`user_highlight_index` in src/sase/ace/tui/command_line/popup.py). Textual's `clear_options`
clears the highlight without posting a message.

Proposed by phase sase-17x.13.5 (PROPOSED FOLLOW-UP #3) and routed by the sase-17x.13 land
agent, which re-read rule 12 at master ea130c678 and found it unchanged.

---

\## Memory update

- **Path:** `tui_perf.md`

Rewrite rule 12: a guard flag cleared in finally: does not work for OptionList, because OptionHighlighted is queued and handled after the flag is cleared. Recommend instead a check that survives the message queue: count pending programmatic echoes per row (decrement when the echo arrives) and drop messages whose Option is no longer in the current list, or compare against the last programmatic index or a generation counter. Cite CommandLinePopup (src/sase/ace/tui/command_line/popup.py) as the reference implementation, and drop the call_later wording unless a widget whose echo really is synchronous still needs it.

## Notes

[2026-09-26T11:15:00Z · sase-1ae.1] Reconcile audit (epic sase-1ae, phase reconcile): the stored proposed_change overstates the defect. Per the consolidated audit (research:202609/memory_bead_backlog_audit/memory_bead_backlog_audit.md, section A), a guard flag DOES work in watch_highlighted (the synchronous guard pattern is retained there, including explicit scroll if needed) — it fails only in the queued OptionHighlighted event handler, where the message arrives after finally: clears the flag. The reference-phase edit must explain why checking only the queued handler fails and when CommandLinePopup needs pending-echo counts plus option identity; do NOT apply the bead blanket claim that finally guards never work.

[2026-09-26T12:11:09Z · sase-1ae.2] Applied audit A4 (bead replacement rejected: eight watch_highlighted overrides clear in finally correctly). Verified: agent_list.py:455-500, popup.py:306-379. Regenerated; sase validate green.

## Lineage

```mermaid
flowchart TD
    n0["sase-195: tui_perf.md rule 12: a synchronously cleared guard flag never catches queued OptionList highlight echoes [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.d.final][1] | Verify sase-195 proposed rule-12 text against the watch_highlighted override pattern for consolidated memory bead audit | 1 |
| read-by | [agent:research.d.grk][2] | Audit remaining pending memory beads for valid update recommendations | 1 |
| read-by | [agent:research.d.mus][3] | Auditing open memory beads for valid memory update recommendations | 1 |
| read-by | [agent:sase-1ae.2][4] | reference phase needs task state | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.mus/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ae.2/README.md

<!-- sase:referenced-by:end -->
