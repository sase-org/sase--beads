# Bead: sase-1wb — \_holding\_kind labels explicit-zero LLM workers 'wait monitor' before checking turn\_kind

[Bead Pages](../README.md) / sase-1wb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.79.final` · **Size:** small
**Created:** 2026-12-01 18:41:37 EST · **Closed:** 2026-12-02 09:28:31 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ow][1] | Adjacent zero-weight classification defect: sase-1ow covers Agents-tab status bucketing of -w 0 wait monitors; sase-1wb covers the capacity view mislabeling explicit-zero LLM workers as wait monitors |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ow/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/core/runner_slots/_capacity_view_rows.py:_holding_kind`

`_holding_kind()` checks `weight_source == "explicit_zero"` first and returns
`"wait monitor"` before ever looking at `turn_kind`:

\```python
def _holding_kind(entry, claim, record) -> str:
    if str(entry.get("weight_source")) == "explicit_zero":
        return "wait monitor"
    turn_kind = getattr(record, "turn_kind", None)
    if turn_kind == "monitor":
        return "verify monitor"
    ...
\```

A user-authored zero-weight LLM worker (for example a `%q(w=0)` launch, which records
`queue_weight: 0.0` with `queue_weight_explicit: true` but has no monitor turn) is
therefore labeled `wait monitor` in the capacity inspector's RUNNING AT ZERO WEIGHT
section, in `sase agent load`, and in copied JSON, even though it is a real LLM turn.

\## Fix sketch

Check `turn_kind == "monitor"` (and gate roles) before the `explicit_zero` branch, so
only actual monitor turns become `wait monitor` and explicit-zero LLM workers stay
`worker`. Extend the capacity-view tests with an explicit-zero non-monitor record.

\## Why it matters now

The planned capacity-inspector model column suppresses model display for monitor/gate
rows (their `agent_meta.json` inherits the starter's model purely for follow-up
inheritance). With this misclassification, a `%q(w=0)` LLM worker would also lose its
model display. Found by the capacity-model research swarm (research.79) and verified
against master (3064121206).

---

\## Bug

- **Location:** `src/sase/core/runner_slots/_capacity_view_rows.py:_holding_kind`

Launch any LLM worker with an explicit zero queue weight (e.g. %q(w=0)); open the capacity inspector or run 'sase agent load': the row's kind reads 'wait monitor' instead of 'worker' because weight_source == explicit_zero short-circuits before turn_kind is checked.

## Notes

[2026-12-02T14:28:31Z · sase-1wd.2] Fixed in identity phase: _holding_kind now checks turn first via shared _record_role helper — monitor+explicit_zero stays wait monitor, gate/parallel/worker unchanged, explicit-zero LLM worker is now worker. Verified by tests/test_capacity_view_models.py (explicit-zero worker and monitor cases) and sase tool run check STATE succeeded.

## Lineage

```mermaid
flowchart TD
    n0["sase-1wb: _holding_kind labels explicit-zero LLM workers 'wait monitor' before checking turn_kind [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.79.final][1] | Verify link and ready status landed after the previous command timed out | 1 |
| read-by | [agent:sase-1wd.2][2] | Need sase-1wb status before closing it for the _holding_kind fix | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.79.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wd.2/README.md

<!-- sase:referenced-by:end -->
