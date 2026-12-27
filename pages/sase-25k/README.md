# Bead: sase-25k — Split notification-gates.md so new gate docs fit under the reference word cap

[Bead Pages](../README.md) / sase-25k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-259.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.land/README.md) · **Size:** medium
**Created:** 2026-12-27 03:55:29 EST

## Description

Proposed by phase bead `sase-259.1.4` (note #2) and again by `sase-259.1.5` (note #2); filed by the `sase-259.1` land agent.

`docs/reference/automation/notification-gates.md` is at 6,000 words, exactly the reference cap, so any new sentence fails `just docs-lint`. Three landings have had to cut text to fit (see sase-1uw). In this epic the custom-gate copy section had to stay very short, and the note that Telegram adds copy buttons is one sentence.

---

\## Feature proposal

Split `docs/reference/automation/notification-gates.md` into smaller reference pages. The copy items, fast decision acceptance and recovery sections are the obvious candidates. Keep redirects and update links, then say in the custom-gate copy section how Telegram shows short, long and omitted snippets (today only in sase-telegram `docs/outbound.md`).


Splitting or moving pages needs owner approval under the docs contract, so the epic trimmed text to fit instead.

## Lineage

```mermaid
flowchart TD
    n0["sase-25k: Split notification-gates.md so new gate docs fit under the reference word cap [open]"]
```
