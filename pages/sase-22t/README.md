# Bead: sase-22t — sase-bob: seven tests still expect the old hold reason and ledger schema 11

[Bead Pages](../README.md) / sase-22t

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-229.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.land/README.md) · **Size:** small
**Created:** 2026-12-22 00:54:46 EST

## Description

Proposed by sase-229.6 (note #1); verified by the sase-229 land agent. The epic did not cause this.

Seven sase-bob unit tests still assert behaviour that two later commits changed on purpose. They fail on clean base 4061216 in CI run 50960988882 (both Pythons) and at 8241452 locally.

- Six in `tests/test_reactions.py` expect the hold reason `changed`. The code writes `task changed` since 9d6a293:
  - `test_redo_holds_when_the_live_recipe_drifts_after_reservation` (`edit`, `remove`, `add`)
  - `test_redo_recovered_bead_must_carry_the_reserved_recipe` (`text`, `digest`)
  - `test_redo_never_binds_a_drafted_bead_whose_recipe_was_tampered`
- `tests/test_mirror_tooling.py::test_v11_adds_mirror_digest_defaulting_to_null` asserts `SCHEMA_VERSION == 11`. The ledger is now at 12.

Fix: update the six reason strings, and make the v11 test check that migration without pinning the latest version.

These failures also hold total coverage at 89%, under the 90% floor. Other sase-bob reds are tracked in sase-22j, sase-22k and sase-20u.

Also seen in the same CI run, but passing locally: `tests/test_handoff.py::test_apply_switch_is_idempotent_and_replays_launch_and_drop_refuse` (`failed` instead of `refused`). Check it while here.

---

\## CI failure

- **Node:** `tests/test_reactions.py::test_redo_never_binds_a_drafted_bead_whose_recipe_was_tampered`

Fails on every run: both Pythons in CI run 50960988882 and locally at 8241452, because the expected strings and version are stale.

## Lineage

```mermaid
flowchart TD
    n0["sase-22t: sase-bob: seven tests still expect the old hold reason and ledger schema 11 [open]"]
```
