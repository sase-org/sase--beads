# Bead: sase-1tv — Agents loader still misses warm-load and agents\_ready targets after sase-1t3 (provider 1.8 s cold, slow warm loads p50 4.7 s, agents\_ready 9.0 s)

[Bead Pages](../README.md) / sase-1tv

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1t3.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t3.land/README.md) · **Size:** large
**Created:** 2026-11-18 22:26:17 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1u6][1] | Agents loader worker-side stage cost; caller (a) moves artifacts-dir stats into that loader, so measure both together |
| related | [bead:sase-kn][2] | Earlier attribution of the Agents loader disk stage; read before re-measuring |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1u6/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kn/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/ace/tui/models/agent_loader.py (Agents loader disk/provider/decode substages)`

Epic sase-1t3 (storm/trust/heap recovery) landed every phase, but the Agents loader still misses its stage targets on athena. Graded on the untraced live TUI, instance `1886c10a` (pid 3820644, build `194b1a1ef4`, 4.1 h from 2026-11-18T23:12:45Z, load1 13.9). Filter `~/.sase/logs/tui_startup.jsonl` and `~/.sase/logs/tui_agent_loads.jsonl` by that `app_instance_id`:

- Cold `provider` disk substage at startup: 1.80 s (target < 1 s; research baseline about 6 s). Decode 2.02 s, index 0.45 s, dismissed_snapshot 0.81 s.
- Slow warm `auto_refresh` loads (208 rows; only loads over 2 s are logged): disk p50 2.36 s, provider p50 0.62 s / p95 2.12 s, total stages p50 4.70 s / p95 8.11 s (n=269). Target about 1 s warm.
- `tier1_index_revalidate` (828 rows): disk p50 4.73 s, p95 8.50 s.
- `agents_ready_seconds` 9.02 s and `visible_ready_seconds` 7.78 s (targets 5-6 s and about 6-7 s).

Construction (0.46 s) and process-to-`on_mount` (1.24 s) already pass, so the remaining startup wall is the loader. Re-measure on a quiet host first, without `SASE_TUI_HEAP` (tracemalloc invalidated the sase-1t3.14 soak; see the docs/contribute/perf-runbook.md sase-1t3 soak-verify section). Then attribute decode and provider cost per agent with `SASE_TUI_TRACE=1` spans before choosing a fix.


Every `sase tui` start waits about 8-9 s for a usable Agents list instead of 6-7 s. Background refreshes spend 2-8 s of disk and decode work per tick, which competes with interaction on a loaded host.

## Lineage

```mermaid
flowchart TD
    n0["sase-1tv: Agents loader still misses warm-load and agents_ready targets after sase-1t3 (provider 1.8 s cold, slow warm loads p50 4.7 s, agents_ready 9.0 s) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1fj--code][1] | Check overlap with the Agents loader failure discovered during verification | 1 |
| read-by | [agent:sase-1tz.2.1.land][2] | Item 4: check whether the Agents loader target task already covers main-thread artifacts-dir stats in apply | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1fj.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md

<!-- sase:referenced-by:end -->
