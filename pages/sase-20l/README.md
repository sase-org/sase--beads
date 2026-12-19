# Bead: sase-20l — bob-cli check fails on album choice-rules protocol expectations

[Bead Pages](../README.md) / sase-20l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.8.1.land--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md) · **Size:** large
**Created:** 2026-12-18 22:33:13 EST

## Description

\## CI failure

- **Node:** `native::albums::update::ops::tests::envelope_examples_parse_for_the_span_phase`

Two full `sase tool run check` runs failed on bob-cli base `7ad6be7d2d3550ad41b2c003a0e779dd2fab87b8`: ToolRuns `6dd5b060b04185fe1f7c6b20caf420ad` and `eb6086fd8c0dc8478d7015d12d83d4f8`. Each run reproduced four album update tests where `choice.set` rejects the `rules` key, plus four CLI tests whose expected capability or conditional metadata omits `album_choice_rules_v1` / `location`. The only local source changes are under `src/native/agents/`; the failures are in untouched album paths. Agent Note tests pass after correcting their inert-text assertion. This is a repeatable schema/test mismatch, not a timing failure.

---

\## CI failure

- **Node:** `native::albums::update::ops::tests::envelope_examples_parse_for_the_span_phase`

Identical eight album rule failures occurred in two complete guarded check runs on the same base revision; the assertions fail deterministically on envelope fields and protocol parsing.

## Lineage

```mermaid
flowchart TD
    n0["sase-20l: bob-cli check fails on album choice-rules protocol expectations [open]"]
```
