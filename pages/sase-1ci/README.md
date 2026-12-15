# Bead: sase-1ci — Record short and frontmatter-only prompt drafts instead of silently dropping them from history

[Bead Pages](../README.md) / sase-1ci

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ca.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ca.land.md) · **Size:** large
**Created:** 2026-09-28 19:19:41 EDT

## Description

\## Feature proposal

Record short (<5 word) and frontmatter-only prompt drafts as cancelled prompt history (or another recoverable surface) instead of dropping them. Today `add_or_update_prompt` returns early when `store.is_recordable_prompt(text)` is false (`src/sase/history/prompt_store_mutations.py`), so a short cancelled draft, or one that is only frontmatter, is not recorded anywhere. Decide whether to record them as cancelled-only history rows, store them with an `allow_short`-style flag that the history picker filters by default, or send them to Stash.


The approved sase-1ca plan listed this under "Out of scope and follow-up candidates". The history threshold exists to keep noise out of prompt history, so changing what counts as recordable is a product decision separate from sase-1ca's data-loss fixes for the prompt stash.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ci: Record short and frontmatter-only prompt drafts instead of silently dropping them from history [ready]"]
```
