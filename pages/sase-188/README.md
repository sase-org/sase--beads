# Bead: sase-188 — test\_no\_system\_clock\_display\_sites fails: completion/candidates/catalog\_plans.py reads the process clock directly (482fb46bc)

[Bead Pages](../README.md) / sase-188

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17p.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17p.land/README.md) · **Size:** small
**Created:** 2026-09-24 16:15:52 EDT · **Closed:** 2026-09-25 00:41:45 EDT

## Description

`tests/test_timezone_display_guard.py::test_no_system_clock_display_sites` is red on master
(observed by the sase-17p land agent at 682089c84, 2026-09-24, in `just test-scoped`).
Beside a Command Line hit already routed to active epic sase-17x (block_render.py:105),
it flags bare process-clock calls added by 482fb46bc "feat(completion): TAB completion for
pending plan names" (sase-17z.2; epic sase-17z is closed, so this cannot be a DISCOVERED
ISSUE note on it):

- src/sase/completion/candidates/catalog_plans.py:380
  `int((datetime.now().astimezone() - parsed).total_seconds())`
- catalog_plans.py:403 `parsed.replace(tzinfo=datetime.now().astimezone().tzinfo)`
- catalog_plans.py:410 `tzinfo=datetime.now().astimezone().tzinfo`

Root cause: the pending-plan age/description helper reads the system clock and timezone
directly instead of through `sase.core.time` (the guard's docstring: "Fix new hits by
routing through sase.core.time before extending the allowlist"). Remedy: use the
sase.core.time now/timezone helpers for the relative-age computation and the naive-time
tzinfo fallback; do not extend `_ALLOWED_CLOCK_DISPLAY_SITES`.

Not caused by epic sase-17p (its diff touches no completion candidate provider).

---

\## CI failure

- **Node:** `tests/test_timezone_display_guard.py::test_no_system_clock_display_sites`

Deterministic static AST guard over src/sase: it reports the same three catalog_plans.py call sites on every run; no timing or environment dependence.

## Notes

[2026-09-25T04:41:45Z · sase-18f.land] Fixed by 55936f429 (sase-18f.3): wait-check scan-once contracts restored through a run-scoped meta cache, the summary-text test updated for deferred_unconfirmed, and catalog_plans/block_render/extras routed through sase.core.time. tests/test_axe_chop_wait_checks.py, tests/test_axe_chop_incremental_scans.py and tests/test_timezone_display_guard.py pass at master ae34dba20 and in the full lane of sase tool run check 75a50498a073b91294abbb51b7db5b07. Verified by the sase-18f land agent.

## Lineage

```mermaid
flowchart TD
    n0["sase-188: test_no_system_clock_display_sites fails: completion/candidates/catalog_plans.py reads the process clock directly (482fb46bc) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-18f.3][1] | tests-core phase needs clock-guard analysis | 1 |
| read-by | [agent:sase-18f.land][2] | Confirm close landed | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.land/README.md

<!-- sase:referenced-by:end -->
