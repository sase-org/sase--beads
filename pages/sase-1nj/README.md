# Bead: sase-1nj — Worker publication rows request a pre-commit primary revision the published run never carries, so they never acknowledge and consume every bounded retry

[Bead Pages](../README.md) / sase-1nj

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1nf.10.1.9.1.6.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.10.1.9.1.6.land/README.md) · **Size:** large
**Created:** 2026-10-22 08:43:23 EDT · **Closed:** 2026-10-26 13:49:29 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1c0][1] | Adjacent primary_revision matching defect in deferred prompt-archive restore; a shared revision-association fix may cover both |
| related | [bead:sase-1nf.11][2] | Dud rows consume the bounded drain budget this phase will spend |
| related | [bead:sase-1rc][3] | Same refusal text, but sase-1nj's cause (pre-commit requested revision) was fixed by sase-1nv.3; this row requests the post-commit SHA |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1c0/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1nf/sase-1nf.11.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1rc/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1nf.10.1.9.1.6.4 (PROPOSED FOLLOW-UP #3) and triaged by the sase-1nf.10.1.9.1.6 land agent.

Symptom: worker publication rows ask for a primary revision that the published run will never carry. They therefore never acknowledge. Because selection is active-first, they also consume every bounded retry call.

Observed on athena/sase, 2026-10-22T11:19:38Z, during `sase agent sync --project sase --retry-quarantined --retry-limit 1 --retry-error-class timeout --json`:

- The selector picked active row `bbugyi200.athena.sase-1nf.10.1.9.1.6.2@50ef6ba498ff`.
- The worker started at sase `50ef6ba498` and core `461e7a1`. Its stitch commits were sase `16d63cf9b0` and core `1503d604`. Its rows request the pre-commit revisions `50ef6ba498ff` and core `461e7a1`.
- The published snapshot run carries `16d63cf9b0`.
- The drain itself was healthy: inventory, planning, and validation were clean, with no digest mismatch. The ack gate still refused. Offline `decide_publication_request_completion` (sase-core `crates/sase_core/src/agent_publication_recovery/complete.rs`, added in sase-1fs.2) reproduces `fulfilled=false`, reason `required page exists without the requested primary revision`.
- The row went from 2 to 3 attempts and was quarantined. In the follow-up batch of 5 at 11:25:06Z, two resumed active rows re-failed their gates the same way.

Result: the limit-1 timeout canary never reached a stopped timeout row. This is part of why acceptance check 1 of sase-1nf.10.1.9.1 ("a named formerly failing request publishes within 120 s") is still missing.

Root cause not yet traced. Candidates:

1. The request is enqueued with the workspace HEAD from before the host-owned finalizer creates the stitch commit.
2. `revision_associated` does not accept a published run whose recorded commits descend from the requested revision.

Investigate where worker rows take their `primary_revision` (`src/sase/agents_sync/_commit_publication_queue.py`, `publication_completion.py`, `workflows/commit/workflow_publication.py`). Then pick the fix:

- record the post-commit revision, or
- make fulfillment revision-aware, so a run carrying a descendant stitch commit fulfills the request, or
- give provably unfulfillable worker rows an explicit superseded outcome.

Never silently drop requests.

Evidence: the canary summary `file:explicit:4c82a2fd9e41c219eeac5d92` and its companion artifacts on sase-1nf.10.1.9.1.6.4.

---

\## Bug

- **Location:** `sase agents_sync publication request primary_revision recording vs sase-core agent_publication_recovery/complete.rs revision_associated`

On athena, inspect the sase outbox row `bbugyi200.athena.sase-1nf.10.1.9.1.6.2@50ef6ba498ff` (requested revision 50ef6ba498ff) against the published run in the sase agents sidecar, which carries commit 16d63cf9b0. Then call `sase.core.agent_publication_recovery` `decide_publication_request_completion` with that row's pages and runs: it returns fulfilled=false, `required page exists without the requested primary revision`. Any bounded `sase agent sync --retry-quarantined --retry-limit 1 ...` selects such an active row first and fails at the ack gate.


Stale-revision worker rows stay active or quarantined forever and win active-first selection, so bounded canaries and sase-1nf.11 drains burn their budget on them instead of reaching stopped rows of the targeted class.

## Notes

[2026-10-26T17:49:29Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Fixed by sase-1nv phases: 02cd3b39b6 (sase-1nv.3, 2026-10-24, 'name publications with the post-commit SHA'; pre-dispatch HEAD stored separately), core e80f08da/7ec12d2d, and 7b1b437558 (sase-1nv.4, report-first repair for existing stale-revision rows). sase-1nv.5 is still proving recovery on both hosts, so its lander may close this.

## References

- file:explicit:4c82a2fd9e41c219eeac5d92

## Lineage

```mermaid
flowchart TD
    n0["sase-1nj: Worker publication rows request a pre-commit primary revision the published run never carries, so they never acknowledge and consume every bounded retry [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.5l.grk][1] | Need prior publication-materialization beads and the failing agent beads to diagnose current agent_publication drain errors | 1 |
| read-by | [agent:sase-1r8.land][2] | Check whether bob-cli-h4.2's 11-04 retirement (page exists without requested primary revision) matches this closed worker-revision task | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5l.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1r8.land/README.md

<!-- sase:referenced-by:end -->
