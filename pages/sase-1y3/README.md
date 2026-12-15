# Bead: sase-1y3 — %if and %proc merge %{...} branches into one broken agent and drop %repeat

[Bead Pages](../README.md) / sase-1y3

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md) · **Size:** medium
**Created:** 2026-12-14 09:54:33 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1xy][1] | Same typed-admission route; that bead covers clans and waits |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xy/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1xx.6 note #1 (epic sase-1xx); confirmed by the land agent on 370040eb26. It predates the epic.

`prepare_typed_launch_plan` plans each `---` segment as one unit, so alternations and `%repeat` in a segment that also has `%if` or `%proc` never fan out. Both models are merged into one prompt, with stray braces left behind. Projects are already handled, by `split_unit_by_project`.

Commit 0a218c3faf refuses the same mix for `%dispatch`, `%wait(proc=)` and `%wait(unit=)`. Either refuse it here too, or make one unit per branch and round.

---

\## Bug

- **Location:** `src/sase/agent/launch_request_planning.py prepare_typed_launch_plan / expand_prompt_for_typed_launch`

Plan a segment with an `%if::` fence followed by `%{%m:opus | %m:sonnet} do x`. It gives one slot instead of two; the dispatched prompt is `%model:sonnet %{ | } do x`. With `%r:2 do x` it gives one slot and no repeat.

User launches and approved requests that mix `%if` or `%proc` with a model fan-out or `%repeat`.

## Lineage

```mermaid
flowchart TD
    n0["sase-1y3: %if and %proc merge %{...} branches into one broken agent and drop %repeat [ready]"]
```
