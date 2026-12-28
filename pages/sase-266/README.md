# Bead: sase-266 — Telegram code markers land in the wrong place after an emoji

[Bead Pages](../README.md) / sase-266

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-25a.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 19:42:55 EST

## Description

Proposed by `sase-25a.1.4` (note #1); reproduced and filed by `sase-25a.1.land`. The code is in the linked `sase-telegram` repository and is older than that epic.

Root cause: `inbound.reconstruct_code_markers` slices a Python string with the offsets of Telegram's message entities. Telegram counts UTF-16 units and Python counts code points, so every character outside the BMP (most emoji) before a code span moves the backticks one place to the right.

It affects prompts, captions and typed feedback, in private chats and in the shared group. Fix: convert the offsets, for example by slicing the UTF-16-LE encoding, and add a test with an emoji before `code` and `pre` entities.

---

\## Bug

- **Location:** `sase-telegram src/sase_telegram/inbound.py:reconstruct_code_markers`

Send '🎉 run foo now' with foo as code. Telegram reports offset 7, length 3, and the function returns '🎉 run f`oo `now'.

Code in prompts, captions and feedback is cut in the wrong place when an emoji comes before it.

## Lineage

```mermaid
flowchart TD
    n0["sase-266: Telegram code markers land in the wrong place after an emoji [open]"]
```
