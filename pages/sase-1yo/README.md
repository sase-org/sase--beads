# Bead: sase-1yo — Merge the small helpers that are exact copies, and pick one style for durations and byte sizes

[Bead Pages](../README.md) / sase-1yo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6p.plan--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6p.plan.md) · **Size:** large
**Created:** 2026-12-14 18:42:17 EST

## Description

Follow-up from the path-containment cleanup. Leave alone the copies the report says to keep: stdlib one-liners, the lazy-module `__getattr__` boilerplate, and callbacks that only share a name.

When this family lands, add its retired names to `RETIRED_NAMES` in `tools/check_shared_utilities`, so new copies fail `just lint`. Reserve a name only if no legitimate helper shares it; otherwise match the function shape.

Background, counts, and proposed homes: research:202612/thirteen_is_relative_to_helpers/thirteen_is_relative_to_helpers__final.md, Part 3. The counts marked "report" come from it at sase e563d84c4a.

---

\## Feature proposal

Two separate pieces of work:

1. **Merge the small helpers that are exact copies.** In `src/` today: `callable_accepts_keyword` (7 copies), `_take_cells` (7), `_is_lock_unavailable` (4), `float_env` (3), and `_subtract_months` (3). The report adds plugin entry-point discovery (4). `_deep_merge` has 5 definitions, but `config/loading.py` merges lists differently on purpose, so compare behavior first.
2. **Choose one house style for durations, ages, and byte sizes, then apply it.** The report found 39 duration helpers that render 3,661 seconds in 14 different ways, 20 byte formatters that mix KiB, KB, and kB, and 22 age formatters. This part changes what users see and will change screenshots, so the owner should pick the style before any code moves. Candidate homes are `duration_presentation.py` and `disk_footprint_utils.py:format_bytes`.

Land part 1 on its own. It needs no design decision.


The cleanup covered only path-containment helpers. The formatting half also changes what users see, so it needs a style decision first.

## References

- research:202612/thirteen\_is\_relative\_to\_helpers/thirteen\_is\_relative\_to\_helpers\_\_final.md

## Lineage

```mermaid
flowchart TD
    n0["sase-1yo: Merge the small helpers that are exact copies, and pick one style for durations and byte sizes [ready]"]
```
