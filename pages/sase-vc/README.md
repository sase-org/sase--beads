# Bead: sase-vc — Revalidating Tier-1 index reads re-stat every hidden row and take minutes

[Bead Pages](../README.md) / sase-vc

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0fr--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0fr.md) · **Size:** medium
**Created:** 2026-08-28 17:52:39 EDT

## Description

A revalidating Tier-1 artifact-index read runs `repair_stale_rows_for_query`, which re-stats every `hidden = 1` row. On this host that is 4,507 hidden rows.

While diagnosing Agents-tab completed-row starvation (`plan:202608/agents_window_completed_starvation.md`), the recovery load `source=tier1_index_revalidate` in `~/.sase/logs/tui_agent_loads.jsonl` on 2026-08-28 took **137 s** of disk time (`agents=316`). A cached unwindowed read of the same visible set is ~500 ms; the extra minutes are the hidden-row restat, not the absence of a window.

ACE arms this revalidate after each cached Tier-1 load and fires it 2 s after input goes quiet (at most every 300 s). After a TUI restart that is the path that eventually restores DONE history — and why the missing rows "reappeared while I was typing".

The starvation tale now takes one cached unwindowed prefix-completion read instead of waiting on this revalidate. The 137 s hidden-row restat remains.

\## Bug

- **Location:** `crates/sase_core/src/agent_scan/index.rs` (`repair_stale_rows_for_query`)

Restart `sase ace` on a home dir whose index has thousands of `hidden = 1` rows. After first paint, wait for `source=tier1_index_revalidate` in `~/.sase/logs/tui_agent_loads.jsonl`. On this host that load restatted 4,507 hidden rows and ran for 137 s.

The Agents tab stays on a bounded prefix (or waits minutes) for a revalidate that is supposed to be a quiet background freshness pass. Typing during the restat is how the missing DONE rows used to reappear.

Do not fix this by skipping revalidate entirely or by making every ACE refresh unwindowed. Cached reads must stay read-only; the defect is restatting hidden rows on the revalidate path.

---

\## Bug

- **Location:** `crates/sase_core/src/agent_scan/index.rs (repair_stale_rows_for_query)`

Restart sase ace on a home dir with thousands of hidden=1 index rows. After first paint, wait for source=tier1_index_revalidate in ~/.sase/logs/tui_agent_loads.jsonl. On this host that load restatted 4507 hidden rows and ran 137s.

The post-startup revalidate that is supposed to be a quiet freshness pass blocks disk for minutes; DONE history used to reappear only when that 137s load finished.

## +1 Evidence

> **+1** by `sase-zu.8.land` · 2026-09-13 17:57:37 EDT
> **Observed since:** 2026-09-13 17:45:07 EDT
>
> Post-sase-zu.8 corroboration from the sase-zu.8.5 measured acceptance on athena (2026-09-13, master ef254fd6dc, sase-core pin 23f19f0/schema 30): tier1_index_revalidate re-signs ~6,800 hidden-row marker signatures (~1.1 s) on every periodic revalidate because repair_stale_rows_for_query still processes every hidden row. Epic sase-zu.8 bounded the rest of Tier 1 revalidate (selected-cap candidates plus a source-reconcile watermark), so hidden-row repair is now the dominant revalidate term. Remediation unchanged: bound or incrementalize hidden-row repair in sase-core without losing unhide detection.

## References

- [plan:202608/agents\_window\_completed\_starvation.md](https://github.com/sase-org/sase--plans/blob/main/202608/agents_window_completed_starvation.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-vc: Revalidating Tier-1 index reads re-stat every hidden row and take minutes [ready]"]
```
