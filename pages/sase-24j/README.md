# Bead: sase-24j — bob-plugins: edit an existing item in the Property Editor List stage

[Bead Pages](../README.md) / sase-24j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-24e.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.land/README.md) · **Size:** medium
**Created:** 2026-12-24 06:57:29 EST

## Description

The Property Editor's List stage can add and remove items but cannot edit one. Fixing one word means removing the item and typing it again, and the new item goes to the end of the list.

This matters most for the Agent instructions setting that epic sase-24e.1 added. Its items are whole sentences, and Bob renders them in order. Every other list setting has the same limit, such as project name aliases.

The List stage lives in the `298*-plugin-property-editor-*` fragments of `plugins/bob-ledger-tools/src/` in bob-plugins. The Agent instructions stage wraps it in `298zc-plugin-property-editor-agent-instructions.js`, where an item can be long and wraps.

Proposed by phase sase-24e.1.3 (PROPOSED FOLLOW-UP, note #2); filed by sase-24e.1.land.

---

\## Feature proposal

Let the List stage open an existing item for editing in place, keeping its position, with the same line folding and validation as a new item.

Epic sase-24e.1 only had to register the new setting on the existing List stage. The missing edit action predates it and affects every list setting.

## Lineage

```mermaid
flowchart TD
    n0["sase-24j: bob-plugins: edit an existing item in the Property Editor List stage [open]"]
```
