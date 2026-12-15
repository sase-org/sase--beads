# Bead: sase-1b9 — sase-telegram test\_launch\_approval\_uses\_the\_same\_singleton\_renderer fails: %id rejects session= keyword

[Bead Pages](../README.md) / sase-1b9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ab.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ab.land.md) · **Size:** large
**Created:** 2026-09-27 08:33:33 EDT · **Closed:** 2026-10-26 13:56:50 EDT

## Description

In sase-telegram, `test_launch_approval_uses_the_same_singleton_renderer` fails on a
clean tree: the `%id` directive rejects the `session=` keyword the test passes. This is
xprompt directive fallout, not the gate-turn rename.

Proposed by sase-1ab.6 note #1 (the telegram cutover phase reproduced it identically on
the clean tree before its change). Find which sase change made `%id` reject `session=`,
then update the telegram test (or its fixture prompt) to the current `%id` contract.
Verify with `sase tool run check` in sase-telegram.

---

\## CI failure

- **Node:** `tests/test_launch_approval.py::test_launch_approval_uses_the_same_singleton_renderer`

The sase-1ab.6 phase reproduced it identically on the clean tree before its own change; the rejection is a deterministic directive-parse error.

## Notes

[2026-09-27T12:34:23Z · sase-1ab.land] Correction: the node_id field is wrong. The failing node lives in the sase-telegram repo at tests/test_custom_gates.py::test_launch_approval_uses_the_same_singleton_renderer (origin/master line 1070), not tests/test_launch_approval.py.

[2026-10-26T17:56:50Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. The test still uses '%i(telegram_launch, session=reviewer)' (sase-telegram tests/test_custom_gates.py:1096), and sase HEAD accepts %id(..., session=...) (src/sase/macro/_directive_collect_main.py:306-345). test_custom_gates.py passes against sase HEAD (part of 37 passed), and telegram CI is green at af65e20.

## Lineage

```mermaid
flowchart TD
    n0["sase-1b9: sase-telegram test_launch_approval_uses_the_same_singleton_renderer fails: %id rejects session= keyword [closed]"]
```
