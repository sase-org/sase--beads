# Bead: sase-1yv — Retire expected\_commit\_policy

[Bead Pages](../README.md) / sase-1yv

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `expected_commit_policy`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yu.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.2/README.md) · **Size:** small
**Created:** 2026-12-15 13:05:25 EST

## Flag

- **Key:** `expected_commit_policy`
- **Remove by date:** `2027-03-15`
- **Remove by release:** `v0.21.0`
- **Due states:** `live`, `soon`, `due`

## Description

Stamp a commit_expectation launch fact on coder, phase-worker, and task-worker launches and settle whether each session committed or explained why not.

---

\## Feature flag `expected_commit_policy` · beta

- **On:** Coder, work_phase_bead, and work_task_bead launches are stamped with a commit_expectation object in agent_meta.json that follow-ups inherit; settlement records a typed commit-expectation status and the TUI, receipt, notification, bead note, and sase final context surface it.
- **Off:** No commit_expectation stamp is written, nothing is settled, and every completion surface behaves exactly as before the expected-commit policy epic.

**Remove when:** The expected-commit policy epic sase-1yu lands: its acceptance-and-flag phase deletes the Off branches, makes the On branches unconditional, removes the registry entry, and closes this bead (flag_lifecycle = scaffold).

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Lineage

```mermaid
flowchart TD
    n0["sase-1yv: Retire expected_commit_policy [open]"]
```
