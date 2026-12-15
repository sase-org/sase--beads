# Bead: sase-v4 — Identify the tool that leaked 313 future-dated ace-run month shards

[Bead Pages](../README.md) / sase-v4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0fl--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0fl.md) · **Size:** large
**Created:** 2026-08-28 14:07:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [plan:202608/ace_stale_node_status.md][1] | discovered while repairing ACE stale node-status watches |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/ace_stale_node_status.md

<!-- sase:links:end -->

## Description

On 2026-07-24 between 22:10:32 and 23:02:49 local, something created 313 future-dated ace-run month shards under the real sase project artifact store. Each shard has only empty day directories and no files. Names run from `202704` through `213601`. A grep of `tests/` and `src/` during `plan:202608/ace_stale_node_status.md` did not identify the creator.

Inventory snapshot: `file:explicit:46062759532d6978597e0985`.

Do not delete the shards until the creator is identified. Likely a test or tool that wrote through the unsandboxed home on 2026-07-24.

---

\## Bug

- **Location:** `~/.sase/projects/gh_sase-org__sase/artifacts/ace-run (313 YYYYMM dirs such as 213601)`

List six-digit month dirs under gh_sase-org__sase/artifacts/ace-run with names after the live YYYYMM; they are empty day trees created 2026-07-24 22:10-23:02. Inventory: file:explicit:46062759532d6978597e0985

Previously starved ACE startup watches so live agent statuses lagged up to 60s. Watcher now ignores future shards; the leak into the real ~/.sase remains. Do not delete the shards until the creator is identified.

## +1 Evidence

> **+1** by `sase-zw.land` · 2026-09-13 18:30:39 EDT
> **Observed since:** 2026-09-13 18:20:06 EDT
>
> sase-zw.5 note #2 proposes rejecting future trusted launch timestamps before mkdir. Landing at 8f7dad695b independently finds future month dirs 202704 and 202712 still under the canonical live ace-run root; the originating tool remains unidentified. Existing task owns finding and preventing future-shard creation, so preserve this proposal here rather than create another task. The disk epic owns safe empty-shard retention, not inventing a new explanation of the original leak.

## References

- file:explicit:46062759532d6978597e0985

## Lineage

```mermaid
flowchart TD
    n0["sase-v4: Identify the tool that leaked 313 future-dated ace-run month shards [ready]"]
```
