# Bead: sase-1vq — Make artifact-link full reconcile interruptible including first-store reduction

[Bead Pages](../README.md) / sase-1vq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1hb--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1hb.md) · **Size:** large
**Created:** 2026-11-27 13:12:38 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1rt][1] | same reconcile path; this bead is interruptibility of first-store reduction |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1rt/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Make a full artifact-link reconcile interruptible, including the first-store
reduction inside `preview_reconciled_aggregate`.

The 2026-11-27 10:33 apollo digest (plan
`plan:202611/artifact_link_job_budgets.md`) timed bob-cli's full reconcile at
88–102s. `preview_reconciled_aggregate` only checks the deadline between
stores, so reducing the first store cannot stop mid-store. Under load the
chop used to start that ~100s step with ~65s of budget left and die at the
300s axe timeout.

\## Why this is out of scope

`plan:202611/artifact_link_job_budgets.md` only refuses to start a full
reconcile unless remaining budget covers the learned estimate times a 1.5
margin (or a priority tick skips the sweep so reconcile gets the whole
budget). Making the reduction itself cancelable is the base-cost work that
plan left as follow-up.

---

\## Feature proposal

Make a full artifact-link reconcile interruptible, including first-store reduction inside preview_reconciled_aggregate (~100s and currently uninterruptible mid-store).


plan:202611/artifact_link_job_budgets.md only refuses to start a full reconcile without estimate×1.5 headroom or a priority tick; cancelable reduction is the base cost that plan left as follow-up.

## References

- [plan:202611/artifact\_link\_job\_budgets.md](https://github.com/sase-org/sase--plans/blob/main/202611/artifact_link_job_budgets.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1vq: Make artifact-link full reconcile interruptible including first-store reduction [ready]"]
```
