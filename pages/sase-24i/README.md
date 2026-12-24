# Bead: sase-24i — sase-bob: a task that only mentions http://, mailto: or \[\[ stops intake for every task

[Bead Pages](../README.md) / sase-24i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-24e.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.land/README.md) · **Size:** small
**Created:** 2026-12-24 06:57:16 EST

## Description

`leaks_links()` in `src/bob_sase/mirror.py` treats any `[[`, `http://`, `file://`, `obsidian://` or `mailto:` in bead text as a leaked vault link. It cannot tell a real link from a sentence that only mentions the syntax. `Harvest._privacy_leak()` in `src/bob_sase/harvest.py` runs it over the bead's description and every prose field, and one match calls `_trip(TRIP_PRIVACY)`. That stops intake for every task until someone runs `sase bob dispatch resume`.

`clean_line()` only strips complete links, so text such as `http:// links` or an unclosed `[[` reaches the bead unchanged.

Root cause and a possible fix: epic sase-24e.1 hit the same problem for inherited `agent_instructions` and added `mirror._unlinked()`, which rewords leftover link syntax after real links have been withheld. Using it for task lines too would fix this. It changes the mirror text of those lines, so their stored mirror digest changes as well. The phase left task lines alone for that reason. The alternative is to make `leaks_links()` match only syntax that has a target.

Real links must still be withheld, and a real leak must still trip.

Proposed by phase sase-24e.1.5 (PROPOSED FOLLOW-UP, note #1); confirmed by sase-24e.1.land.

---

\## Bug

- **Location:** `sase-bob src/bob_sase/mirror.py leaks_links(), called by src/bob_sase/harvest.py _privacy_leak()`

On sase-bob f4851c6 with a debug bob from bob-cli 3ba71d0b8, put '- [ ] #task Never add http:// links #agent ^httpword' in a scratch vault project note. prepare_bead_projection(request).worker.text is 'Never add http:// links', and leaks_links() returns True for it. 'Explain the [[ syntax' does the same. I confirmed the match, not a live trip.

One such #agent task sets the privacy trip at harvest, which pauses intake for all of Bryan's tasks until he resumes dispatch by hand.

## Lineage

```mermaid
flowchart TD
    n0["sase-24i: sase-bob: a task that only mentions http://, mailto: or [[ stops intake for every task [open]"]
```
