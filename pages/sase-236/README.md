# Bead: sase-236 — Admit approved launches soon after the grant instead of waiting for the 5-minute TaskTriage poll

[Bead Pages](../README.md) / sase-236

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1po](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1po/README.md) · **Size:** large
**Created:** 2026-12-22 11:52:57 EST

## Description

An approved Bob launch waits for the next `bead_task_triage` pass, because nothing wakes TaskTriage when a grant is recorded. The job runs in the 300 s `checks` lane (`src/sase/default_config.yml:1663`), and admission is the last step of its pass (`src/sase/scripts/_bead_task_triage_admission.py`).

Measured on athena over 34 approved launches, Dec 19 to 22: grant to reservation took a median 238 s (p25 141 s, p75 313 s, max 1360 s).

Proposal: run admission soon after a grant is recorded, and keep the five-minute poll as a backstop. Admission relies on the TaskTriage lock being held for the whole pass, so any new trigger must keep that single-submitter guarantee.

---

\## Feature proposal

Run approved-launch admission soon after a grant is recorded, keeping the 5-minute TaskTriage poll as a backstop.

Found during a research-only turn on Bob launch latency; no code changes were in scope.

## References

- file:explicit:5088e2d9ac6a0fddc96e5902

## Lineage

```mermaid
flowchart TD
    n0["sase-236: Admit approved launches soon after the grant instead of waiting for the 5-minute TaskTriage poll [open]"]
```
