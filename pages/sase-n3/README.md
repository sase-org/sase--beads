# Bead: sase-n3 — Unify approval-time plan publication behind a single writer

[Bead Pages](../README.md) / sase-n3

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.03e](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.03e.md) · **Size:** large
**Created:** 2026-08-16 10:09:05 EDT · **Closed:** 2026-08-22 11:26:29 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1vu][1] | Earlier plan-file add/add collision from the retired approval-time dual writer; same collision class, different writer |
| related | [bead:sase-kb][2] | same dual-writer collision class (add/add on 202608/<plan>.md from 'Add SDD files for …' vs another writer). sase-kb remediates repo-open sidecar refresh; this task remediates the two publishers themselves. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1vu/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kb/README.md

<!-- sase:links:end -->

## Description

After plan_archive_publication_recovery, the two approval-time publishers still write the same canonical plan path into sase--plans with different commit messages:

- src/sase/axe/run_agent_exec_plan_accept.py commits "Add SDD files for <plan>" with push_after_commit=True
- sase._plan_archive_approval.archive_approved_plan commits "Archive approved plan <plan>" with a verified synchronous push

They now converge on create_time (archive reuses an existing destination stamp), so they no longer add/add-conflict on rebase. The redundant second write remains: every approval still produces two commits for one plan, two messages, and two publication paths that must stay byte-identical forever.

Scope: pick one publisher, delete or no-op the other for the canonical 202608/<plan>.md write, and keep a single commit message / push policy. Do not redo the reset-and-replay recovery work.

Out of scope of this task: migrating the SDD publication stack into sase-core.

Evidence: plan_archive_publication_recovery.md root-cause §1 and out-of-scope "The dual-writer design itself." Related (not a duplicate): sase-kb tracks repo-open add/add conflicts on "Add SDD files for …" commits; that is the same dual-writer collision class, but its remediation is sidecar refresh recovery rather than unifying the publishers.

## Notes

[2026-08-16T14:09:51Z · 03e] RELATED: sase-kb — same dual-writer collision class (add/add on 202608/<plan>.md from 'Add SDD files for …' vs another writer). sase-kb remediates repo-open sidecar refresh; this task remediates the two publishers themselves.

[2026-08-22T15:26:29Z · sase-s2.land] Epic sase-s2 replaced the approval-time dual-writer design with host-owned pre-terminal archive publication and an explicit legacy fallback. Landing audit at HEAD 62538c4b0 verified 230 focused tests, including the historical two-writer sidecar race, canonical saved_plan_path consumption without a runner Add SDD files commit, artifact-link linear history, and current/legacy response behavior. This task is therefore superseded by the completed epic implementation.

[2026-08-25T22:01:01Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-kb

## Lineage

```mermaid
flowchart TD
    n0["sase-n3: Unify approval-time plan publication behind a single writer [closed]"]
```
