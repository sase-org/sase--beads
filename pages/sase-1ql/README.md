# Bead: sase-1ql — test\_create\_review\_button\_enters\_review\_and\_back\_restores\_configure sees create-project availability still 'checking' under the full xdist lane

[Bead Pages](../README.md) / sase-1ql

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1pj.6.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pj.6.1.land.md) · **Size:** large
**Created:** 2026-11-01 13:31:26 EST · **Closed:** 2026-11-17 11:03:16 EST

## Description

\## Flake report

- **Test:** `tests/ace/tui/modals/test_new_project_create_execution.py::test_create_review_button_enters_review_and_back_restores_configure`
- **Repro:** `sase tool run check (full 4-worker xdist escalation)`

Proposed by phase sase-1pj.6.1.2 (PROPOSED FOLLOW-UP note #2, 2026-10-31) and filed by the sase-1pj.6.1 land agent.

- Failure: during that phase's `sase tool run check`, which escalated to the full 4-worker xdist suite, this test observed the create-project availability state still at `checking` 0.6 seconds after it opened the review step. It expected the resolved state.
- Pass: a focused rerun of the same node on the same tree passed.
- Fail rate: 1 failure in 1 full parallel run; 0 failures in 1 focused serial rerun. It was not reproduced serially.
- Unrelated to the phase: sase-1pj.6.1.2 changed only staged pipe/successor recovery code, which is not in the new-project modal's import closure.
- Likely area: a fixed 0.6 s wait on an async availability probe, which a loaded xdist worker can outrun. Confirm this before changing the test, and never weaken the assertion.

## Notes

[2026-11-03T16:16:12Z · sase-1r2.3] TAKEN OVER by sase-1r2.3: no live owner found; the latest Master Gate failure (run 41652212970) still reproduced the checking state. I will diagnose and fix or leave a proposed follow-up with evidence.

[2026-11-17T16:03:16Z · 1dg] Backlog triage: 26b50ca525 replaced the fixed pilot.pause(0.6) with wait_for(_create_availability.status == "available") — the bead's identified root cause.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ql: test_create_review_button_enters_review_and_back_restores_configure sees create-project availability still 'checking' under the full xdist lane [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1qt.land--4][1] | Refresh current backlog and epic ownership review | 1 |
| read-by | [agent:sase-1r2.3--3][2] | Verify TAKEN OVER note ownership before closing blocking-flakes phase | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1r2.3.md

<!-- sase:referenced-by:end -->
