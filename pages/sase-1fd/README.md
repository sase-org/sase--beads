# Bead: sase-1fd — tui\_perf.md: never paint a whole document into one Static; use a Line-API ScrollView

[Bead Pages](../README.md) / sase-1fd

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1es.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1es.land/README.md) · **Size:** small
**Created:** 2026-10-02 23:47:31 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1f2][1] | Both add rules to tui_perf.md; coordinate edits to the same note |
| related | [bead:sase-1fe][2] | The tui_perf.md rule records the one-big-Static scaling problem these panels may share |
| related | [bead:sase-1fq][3] | Same note (tui_perf.md); Line-API ScrollView rule pending there |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1f2/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1fe/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1fq/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `tui_perf.md`

Proposed by sase-1es.8 (note #2). Epic sase-1es (plan:202610/pager_performance.md) required this follow-up. Add a rule to `tui_perf.md`: "Never paint a whole document into one `Static`. Textual's Static renders and caches strips for every row of its renderable; the compositor does not virtualize rows of one big renderable. For long content, use a Line-API `ScrollView` (`render_line`, `virtual_size`, a bounded strip LRU), like `src/sase/pager/_screen_widgets.py` `PagerBodyScroll`." Evidence: on master before sase-1es, a 2,000-line pager mount made about 486k `Text.__rich_console__` calls and took 14s. A 20k-line open took 145s and 5.7GB. After the ScrollView swap (54427ed47c), 2k mounts in about 0.8s and 20k RSS is about 150MB. Also correct any remaining "one big renderable is virtualized" wording in memory. The src-side `_layout.py` docstring was already rewritten in 54427ed47c. Related but separate: sase-1f2 adds sase-1ez rules to the same note.

## Lineage

```mermaid
flowchart TD
    n0["sase-1fd: tui_perf.md: never paint a whole document into one Static; use a Line-API ScrollView [ready]"]
```
