# Bead: sase-268 — A photo sent as the reply to a Telegram prompt launches an agent instead of answering

[Bead Pages](../README.md) / sase-268

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-25a.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.land/README.md) · **Size:** medium
**Created:** 2026-12-27 19:43:30 EST

## Description

Proposed by `sase-25a.1.5` (note #2); confirmed by reading and filed by `sase-25a.1.land`. The code is in the linked `sase-telegram` repository. It did the same before the shared group existed, but the reply box that the group opens for typed answers makes it likelier.

`inbound_handlers/images.py` never looks at the message being replied to, and `dispatch._dispatch_message` asks `_answers_prompt` only for text. So a photo with a caption, sent as the reply to a feedback or custom-answer prompt, starts a new agent with the caption as its prompt. The prompt stays open.

Decide what a photo reply should do: take the caption as the answer and attach the image, or say that only text can answer. In both cases it must not launch an agent. Cover single photos, image documents and albums.

---

\## Bug

- **Location:** `sase-telegram src/sase_telegram/inbound_handlers/images.py and dispatch.py:_dispatch_message`

Tap Feedback on a gate card, then send a photo with a caption into the reply box. An agent launches with the caption and the prompt stays open. Found by reading, not tried on a phone.

Starts an unwanted agent, and the answer is lost.

## Lineage

```mermaid
flowchart TD
    n0["sase-268: A photo sent as the reply to a Telegram prompt launches an agent instead of answering [open]"]
```
