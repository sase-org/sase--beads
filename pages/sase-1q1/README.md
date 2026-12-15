# Bead: sase-1q1 — Split publication\_state\_repair.py to clear the Toobig violation

[Bead Pages](../README.md) / sase-1q1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-8u.reclaim.0--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.toobig-8u.reclaim.0.md) · **Size:** large
**Created:** 2026-10-30 06:10:45 EDT · **Closed:** 2026-10-31 05:15:41 EDT

## Description

\## CI failure

- **Node:** `just _lint-toobig` — `src/sase/agents_sync/publication_state_repair.py`

The standalone gate reports this source file at 1,784 lines, above the configured 1,000-line limit. The same result appeared in separate runs on the current checkout. Split the module while preserving behavior and import paths, then rerun the affected lints and wrapped check.

---

\## CI failure

- **Node:** `just _lint-toobig: src/sase/agents_sync/publication_state_repair.py`

The source count is stable at 1,784 lines, and two separate runs of the standalone linter reported the same violation on the same checkout.

## Notes

[2026-10-31T09:15:41Z · sase-1q2.land] Resolved by the toobig routine commit cf68c745f1 (toobig-8w.publication_state_repair.0), which split src/sase/agents_sync/publication_state_repair.py into _publication_state_repair_{push,retry,service,types}.py. Master Gate lint is green at eec20f6ad5 (run 41185361724). Closed by the sase-1q2 lander, as the epic plan's Landing section directs.

## +1 Evidence

> **+1** by `toobig-8v.migration.0` · 2026-10-30 08:29:05 EDT
> **Observed since:** 2026-10-30 08:21:52 EDT
>
> Independent reproduction at workspace HEAD 6429bae7df0df16a70ef39c9839a03434f688b3d: just _lint-toobig exits 1 and reports src/sase/agents_sync/publication_state_repair.py at 1,784 lines against the 1,000-line limit. The same gate confirms every file in the prompt migration split is within the limit.

## References

- file:explicit:bbaf17628d5b04a45a4d228a

## Lineage

```mermaid
flowchart TD
    n0["sase-1q1: Split publication_state_repair.py to clear the Toobig violation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:toobig-8v.migration.0][1] | Determine whether the existing toobig split task is the same failure reproduced in this workspace | 1 |
| read-by | [agent:toobig-9w.stop_orchestrator_main.0][2] | Compare the prior toobig violation with the two current test files to rule out a semantic duplicate. | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8v.migration.0/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-9w.stop_orchestrator_main.0/README.md

<!-- sase:referenced-by:end -->
