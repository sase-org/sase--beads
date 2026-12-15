# Bead: sase-1j9 — test\_fast\_success\_matches\_inline hits the 8s soft ceiling under parallel check, passes in isolation

[Bead Pages](../README.md) / sase-1j9

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1io.7.6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1io.7.6.land.md) · **Size:** large
**Created:** 2026-10-09 17:30:53 EDT · **Closed:** 2026-10-26 13:59:34 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-18t][1] | Sibling load flake in the tool suite from the same sase-1io.7.6.2 check; that one is SQLite database-is-locked, this one is an 8s soft-ceiling exit 124. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18t/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/tool/test_inline_escalation.py::test_fast_success_matches_inline`
- **Repro:** full parallel `sase tool run check` / `just check` lane (the failure was on xdist gw8)

Relayed from phase sase-1io.7.6.2 note #4 (PROPOSED FOLLOW-UP, agent sase-1io.7.6.2--1, 2026-10-09). During that phase's `sase tool run check`, this node failed once with exit 124, the 8s soft-ceiling timeout, on worker gw8. The same node then passed in isolation on the working tree and on a clean base (2 passed each). The phase diff did not touch this test (`touched=false`). Fail rate: 1 parallel-lane failure, 0 isolation failures on both trees. The sibling node in the same check (`test_handoff_end_to_end_publishes_one_notification`, database-is-locked) is a different signature and is already tracked on sase-18t. Root cause of the ceiling timeout under load was not identified.

---

\## Flake report

- **Test:** `tests/tool/test_inline_escalation.py::test_fast_success_matches_inline`
- **Repro:** `sase tool run check`

\## Flake report

- **Test:** `tests/tool/test_inline_escalation.py::test_fast_success_matches_inline`
- **Repro:** full parallel `sase tool run check` / `just check` lane (the failure was on xdist gw8)

Relayed from phase sase-1io.7.6.2 note #4 (PROPOSED FOLLOW-UP, agent sase-1io.7.6.2--1, 2026-10-09). During that phase's `sase tool run check`, this node failed once with exit 124, the 8s soft-ceiling timeout, on worker gw8. The same node then passed in isolation on the working tree and on a clean base (2 passed each). The phase diff did not touch this test (`touched=false`). Fail rate: 1 parallel-lane failure, 0 isolation failures on both trees. The sibling node in the same check (`test_handoff_end_to_end_publishes_one_notification`, database-is-locked) is a different signature and is already tracked on sase-18t. Root cause of the ceiling timeout under load was not identified.

## Notes

[2026-10-26T17:59:34Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): DUPLICATE of sase-1fi. Same tests/tool/test_inline_escalation.py fixed SASE_PROVIDER_SYNC_SOFT_CEILING_SECONDS exit-124 under load (8s ceiling, trivial child); sase-1fi's +1 (sase-1eq.5.1.land) already scoped the 8s-ceiling siblings into one fix for the file's fixed ceilings.

## Lineage

```mermaid
flowchart TD
    n0["sase-1j9: test_fast_success_matches_inline hits the 8s soft ceiling under parallel check, passes in isolation [closed]"]
```
