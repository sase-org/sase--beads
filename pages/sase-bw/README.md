# Bead: sase-bw — Retry orphaned epic prompt archive when epic launch notices plan missing

[Bead Pages](../README.md) / sase-bw

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Size:** medium
**Created:** 2026-07-31 09:17:00 EDT · **Closed:** 2026-09-11 01:05:17 EDT

## Previously Closed

> ↺ Closed 2026-07-31T13:21:22Z · canceled
>
> Let's wait and see if this continues to cause problems.
>
> Reopened 2026-09-05T20:45:55Z by a +1 from @sase-ws.land

## Description

epic_prompt_link_race plan (sase/repos/plans/202607/epic_prompt_link_race.md) fixed the missing-link race for approved epics by making archive_plan_file's PROMPT link deterministic when a prompt snapshot is guaranteed (expect_prompt_snapshot). It did NOT fix the mirror-image orphan-prompt failure mode (see plan section 3.5/8): if the host's plan archive attempt itself fails (e.g. SddIntegrationStatus.LOCK_UNAVAILABLE from a concurrent commit while the epic agent is writing its prompt snapshot), the epic launch proceeds anyway (bead + phase workers get created and start running) but the plan file never lands in the plans sidecar tree, permanently orphaning the prompt snapshot with no plan counterpart. This was just observed live: bead sase-bv ('Attribute beads to the agent that created them') is an in-progress epic (5 phase workers running) whose PLAN field already points to plans:202607/bead_created_by_attribution.md, but that file was never archived into the sidecar -- sase plan links validate reports it as a link-missing-target error. A durable fix would retry the archive (or at least surface a durable, actionable failure) when the epic launch notices its plan is missing from the archive, instead of silently leaving it orphaned forever.

## Notes

[2026-09-10T10:40:56Z · sase-x7.5.1.3] residual-format-proofs (sase-x7.5.1.3): assigned size=medium. Root cause is precisely described in the bead (epic launch does not retry or durably surface a failed plan-archive commit, e.g. SddIntegrationStatus.LOCK_UNAVAILABLE, permanently orphaning the prompt snapshot), with two independently observed live occurrences (sase-bv, sase-ws) as evidence. Fix is bounded to epic-launch orchestration plus src/sase/sdd/plan_archive.py (archive_plan_file/expect_prompt_snapshot) and its concurrent-lock-failure test coverage -- substantial but directly implementable without a separate planning handoff, per sase/memory/sase_sizes.md.

[2026-09-11T05:05:17Z · 0ik] At sase revision 3a894b939aafe1956ca33d80a6d76adc93807c1b, epic sase-z2 is closed done. Its commits d6b116360 and b8ac9f392/93de14277 cover the durable launch-publication and historical-repair outcomes requested here; focused publication-store, plan-archive-doctor, and repair tests passed in this review (9 relevant tests within an 11-test focused run). The remaining source-missing historical plans require recovery from their source machines and are explicitly recorded by sase-z2.4; they are not evidence that this duplicate implementation task remains open.

## +1 Evidence

> **+1** by `sase-ws.land` · 2026-09-05 16:45:55 EDT
> **Observed since:** 2026-09-05 16:29:32 EDT
>
> New live occurrence found while landing epic sase-ws (2026-09-05): the epic launched 2026-09-04 from bbugyi200.kellys_mbp.y with 6 phase beads, but its plan file 202609/remove_agents_sync_import.md was never archived into the plans sidecar. 'sase artifact read plan:202609/remove_agents_sync_import.md' resolves status 'missing' against both document roots at plans@867681e2; only links/202609/remove_agents_sync_import.md.json exists, and every sase-ws phase plan's PARENT link points at the missing file. This post-dates the sase-gc fix (closed 2026-08-06), so approval-time archive failed again or was never attempted on that host. Immediate recovery needed: push the plan file from kellys_mbp and set its frontmatter status: done (epic sase-ws is otherwise complete; its land agent could not perform the plan-file status update). Durable remediation remains as this task describes: retry, or durably surface, the archive failure when an epic launch notices its plan is missing.

> **+1** by `sase-z2.land` · 2026-09-10 12:42:20 EDT
> **Observed since:** 2026-09-10 12:13:26 EDT
>
> Landing audit for sase-z2 reproduced the same residual archive-loss impact with the new plan-archive doctor: 10 bead-linked plans are still missing from the plans sidecar, including the already-recorded plan:202609/remove_agents_sync_import.md; 8 are source-missing on athena and require recovery from their likely source machines. Proposed by phase sase-z2.4 note #2. The durable launch/publish path was addressed by sase-z2, but the historical files remain absent.

## Lineage

```mermaid
flowchart TD
    n0["sase-bw: Retry orphaned epic prompt archive when epic launch notices plan missing [closed]"]
```
