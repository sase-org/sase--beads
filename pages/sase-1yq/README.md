# Bead: sase-1yq — Stage-less live ⚒ header chip prints the elapsed time twice (⚒ check · 2m · 2m13s)

[Bead Pages](../README.md) / sase-1yq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.9b.plan--code` · **Size:** small
**Created:** 2026-12-14 20:57:53 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1yp][1] | Sibling header/Runs presentation gap for live tool runs from the same research; both touch how live elapsed and typ are shown |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yp/README.md

<!-- sase:links:end -->

## Description

When a live tool run has no stage count (`stages_expected` is None or 0) and no stage
description, the header chip prints the run's elapsed time twice: once as a rounded age
for the progress slot and once as the exact elapsed time.

Root cause: in `header_chip_text()` (`src/sase/tool/view_vocabulary.py`, running
branch), `progress` falls back to `format_age(elapsed_s)` when there is no `k/n` stage
count, and the line then appends `format_min_sec(elapsed_s)` as the elapsed segment. With
no stage, `detail == progress`, so the chip reads `⚒ check · 2m · 2m13s`.

Since plan 202612/tool_runs_expanded_header_parity.md, the expanded `Tool runs:` header
field renders the same chip text, so the repetition shows in both header states. That plan
deferred this fix (decision `dedupe_stageless_age = defer`) to keep collapsed chip output
byte-identical.

Likely fix: when there is no stage and no `k/n`, omit the progress slot so the chip reads
`⚒ check · 2m13s` (`/ typ …` unchanged). Then update the pinned chip tests and check the
header PNG goldens (`tool_runs_header_*`) and the parity tests in
`tests/ace/tui/test_tool_runs_header_field_parity.py` (the `live_no_stage_counts` case
asserts the `16m` fragment).

---

\## Bug

- **Location:** `src/sase/tool/view_vocabulary.py header_chip_text (running branch)`

.venv/bin/python -c "from sase.tool.view_vocabulary import header_chip_text; print(header_chip_text('check','running',stages_expected=None,elapsed_s=133))" prints '⚒ check · 2m · 2m13s'

Cosmetic: wastes chip width (the collapsed chip already clips in narrow panes) and reads as two different times, in both the collapsed chip and the expanded Tool runs field.

## Lineage

```mermaid
flowchart TD
    n0["sase-1yq: Stage-less live ⚒ header chip prints the elapsed time twice (⚒ check · 2m · 2m13s) [ready]"]
```
