# Bead: sase-1nz — Notify the inbox (Telegram/mobile) when a bead first becomes stranded

[Bead Pages](../README.md) / sase-1nz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1no.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1no.land.md) · **Size:** large
**Created:** 2026-10-24 09:20:50 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1no][1] | Reuses sase-1no's load_stranded_report classifier and stranded_presentation vocabulary; the toast diff in _stranded_toasts.py is the in-memory precedent |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1no/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Send an out-of-band notification (SASE notification inbox, which fans out to Telegram and mobile) when a bead first becomes stranded, so a human learns about it without having ACE open.

Epic sase-1no added one classifier for this: the sase-core `stranded_work_reduce` reducer behind `sase.bead.stranded.load_stranded_report(project)`. ACE shows its verdicts with amber ⚐ flags, a startup-quiet toast (`src/sase/ace/tui/actions/agents/_stranded_toasts.py`), and a one-keystroke resolve modal, and `sase doctor` prints a WARNING. All of these only reach a human who is already looking at ACE or running doctor.

The motivating incident (sase-1n6 E2, about 68 hours with no critical-path progress) went unnoticed because nobody was looking. A periodic host-side check could do this: an AXE chop or an existing scheduler lane that calls `load_stranded_report` for each enabled project. It would diff leaf sets against a small persisted baseline, the way the toast does in memory, and emit one coalesced notification per newly stranded leaf. Each notification would carry the cause sentence from `sase.bead.stranded_presentation` and both remedies: `%id(bead=<id>) #fork:<last turn>` and `sase bead close <id> --note "…"`.

Design points to settle:
- dedupe across restarts;
- respect the reducer's 120 s settle grace;
- never notify on `unknown` verdicts;
- which project set to scan.


The sase-1no epic plan (plan:202610/stranded_epic_work.md, "Non-goals and follow-ups") explicitly kept Telegram, mobile, and inbox notifications for stranded beads out of scope, and left them for the land agent to triage. That epic delivered only the classifier and the ACE and doctor surfaces. Notification delivery is a separate host-side scheduling and dedupe design.

## Lineage

```mermaid
flowchart TD
    n0["sase-1nz: Notify the inbox (Telegram/mobile) when a bead first becomes stranded [ready]"]
```
