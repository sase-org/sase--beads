# Bead: sase-17k — Retire agent\_decks

[Bead Pages](../README.md) / sase-17k

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `agent_decks`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17d.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-17d.3.md) · **Size:** small
**Created:** 2026-09-23 20:54:13 EDT · **Closed:** 2026-09-24 11:41:26 EDT

## Flag

- **Key:** `agent_decks`
- **Remove by date:** `2026-12-22`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

The Agents tab shows one or two deck panels of agent data decks (Main, Files, Tools) and cards instead of the metadata panel plus one Files or LLM Calls panel.

---

\## Feature flag `agent_decks` · beta

- **On:** The Agents tab shows one or two deck panels of agent data decks (Main, Files, Tools) and cards instead of the metadata panel plus one Files or LLM Calls panel.
- **Off:** The Agents tab keeps the legacy metadata panel plus one secondary Files or LLM Calls panel, the p view picker, and the Z zoom modal.

**Remove when:** The agent data decks epic's cut-over phase lands: every Agents detail action targets deck panels and the legacy panels, picker, and zoom modal are deleted.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-24T15:41:26Z · sase-17d.10.1.1] Removed by sase-17d.10.1.1: registry entry, schema block, flag helpers and every Off branch deleted; decks are unconditional.

## Lineage

```mermaid
flowchart TD
    n0["sase-17k: Retire agent_decks [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-17z.1--1][1] | diagnose flag lint failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-17z.1.md

<!-- sase:referenced-by:end -->
