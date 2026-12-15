# Bead: sase-1f2 — tui\_perf.md: add sase-1ez rules for one-live-version caches, gc\_policy-only collector tuning, and late hitches

[Bead Pages](../README.md) / sase-1f2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ez.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ez.land.md) · **Size:** small
**Created:** 2026-10-02 22:36:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1fd][1] | Both add rules to tui_perf.md; coordinate edits to the same note |
| related | [bead:sase-1fq][2] | Same note (tui_perf.md); sase-1ez rules pending there, so coordinate numbering and placement |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1fd/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1fq/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `tui_perf.md`

Proposed by sase-1ez.8 (acceptance phase, note #2). Epic sase-1ez (plan:202610/tui_freeze_gc_heap.md) required this follow-up. Add three rules to `tui_perf.md`. The current rule list (1-15) contains none of them, and rule 8 ("Cache disk reads keyed by mtime") is the rule they refine.

1. **Module snapshot caches hold one live version per path or scope.** Key a module-level snapshot cache by the resolved path or project scope and store the `(stat|signature, value)` pair, so a changed stat replaces the entry. Never keep a count-capped history of `(mtime_ns, size)` keys: superseded versions are never read again and pin full copies (sase-1ez.3 found 22 x 40 MB artifact-index copies). Examples: `artifact_file_explicit._artifact_file_index_cache`, `relations/artifact_links._CACHE`, `relations/link_index._INDEX_CACHE`.
2. **Collector tuning lives only in `src/sase/ace/tui/util/gc_policy.py`.** No other TUI code calls `gc.collect()`, `gc.freeze()`, `gc.set_threshold()`, or `gc.disable()`. Intentional collections run under `gc_telemetry.gc_trigger(<name>)` so `tui_gc_pause` rows and watchdog overlap attribution can tell them apart from automatic ones.
3. **In freeze forensics, a `late` hitch means a whole-process stop, usually GC.** Hitch rows with `late: true` / `detected_by: "watchdog_lateness"` mean the watchdog thread itself was frozen. Check `tui_gc_pause` rows and the hitch's `gc_overlap_s` / triggers, and use `tools/tui_freeze_report`, before blaming the stack the watchdog photographed.

## Lineage

```mermaid
flowchart TD
    n0["sase-1f2: tui_perf.md: add sase-1ez rules for one-live-version caches, gc_policy-only collector tuning, and late hitches [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1es.land][1] | Check whether sase-1es phase follow-ups duplicate this task | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1es.land/README.md

<!-- sase:referenced-by:end -->
