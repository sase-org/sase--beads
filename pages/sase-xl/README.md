# Bead: sase-xl — bead\_task\_triage cannot create snooze gates because shared kwargs include unsupported closed\_at

[Bead Pages](../README.md) / sase-xl

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0gu--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0gu.md) · **Size:** small
**Created:** 2026-09-06 15:29:10 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-w9][1] | Both exercise the real snooze gate path; this runtime keyword mismatch is distinct from the expired test fixture. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-w9/README.md

<!-- sase:links:end -->

## Description

During the authorized 57-task notification review, the supported command `sase axe chop run bead_task_triage -V` logged `Failed to create gate for gh_sase-org__sase:sase-po: create_bead_snooze_gate() got an unexpected keyword argument 'closed_at'` on 2026-09-06 at 15:25 EDT. The overall chop returned success, leaving the snoozed task without its wake gate.

Root cause verified on SASE a45669b26: `_bead_task_triage_gates.create_gate` includes `closed_at` in the common kwargs passed to both task and snooze factories. The real `create_bead_snooze_gate` signature has no such parameter. Align the caller/factory contract and exercise the real snooze factory in a regression test so permissive stubs cannot hide signature drift. Do not modify sase-po's status to work around the missing gate. Small size: precise deterministic keyword mismatch in one factory dispatch path, with a bounded regression.

No duplicate found after bug-only then all-type searches and the last-week task sweep. sase-w9 concerns an expired test fixture and is related but distinct. Inspected active epics; the shared keyword predates their work and no causal owner was found.

---

\## Bug

- **Location:** `src/sase/scripts/_bead_task_triage_gates.py:create_gate; src/sase/bead/snooze_gate.py:create_bead_snooze_gate`

Run sase axe chop run bead_task_triage -V with a snoozed task (observed sase-po on 2026-09-06); the real snooze factory rejects closed_at.

Snoozed tasks cannot receive their wake gate; the chop reports overall success while logging a per-gate TypeError.

## References

- file:explicit:378fad4a7a99ad2de9808462

## Lineage

```mermaid
flowchart TD
    n0["sase-xl: bead_task_triage cannot create snooze gates because shared kwargs include unsupported closed_at [closed]"]
```
