# Bead: sase-25j — sase-telegram: refreshing a stale plan review sends MarkdownV2 as plain text

[Bead Pages](../README.md) / sase-25j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-259.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 03:55:18 EST

## Description

Proposed by phase bead `sase-259.1.5` (note #1); filed by the `sase-259.1` land agent, who confirmed it by reading the code. It has not been reproduced against live Telegram.

In the linked sase-telegram repo, refreshing a stale plan review edits the card with the text from `format_notification`, which is MarkdownV2. `_edit_refreshed_review` calls `telegram_client.edit_message_text` without `parse_mode`, whose default is `None`, so Telegram shows the text as plain text. It dates from commit 4073408 (2026-10-08) and predates the epic.

Fix: pass `parse_mode="MarkdownV2"`, as the other edits of formatted text do, and assert it in a test of the refresh path. No test covers `_edit_refreshed_review` today.

---

\## Bug

- **Location:** `sase-telegram:src/sase_telegram/inbound_handlers/gate_callbacks.py:_edit_refreshed_review`

Read `_edit_refreshed_review` and `_render_refreshed_text` in `src/sase_telegram/inbound_handlers/gate_callbacks.py`, then `edit_message_text` in `src/sase_telegram/telegram_client.py`. In use: let a plan review go stale in Telegram and tap Refresh review.


A refreshed plan card would show backslashes, asterisks and backticks instead of formatting, so it is hard to read before approving.

## Lineage

```mermaid
flowchart TD
    n0["sase-25j: sase-telegram: refreshing a stale plan review sends MarkdownV2 as plain text [open]"]
```
