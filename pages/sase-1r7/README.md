# Bead: sase-1r7 — Adopt SSH publickey credential retries in sidecar push, AXE sidecar runner, finalizer pushes, and bead sync

[Bead Pages](../README.md) / sase-1r7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1r5.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1r5.1.land/README.md) · **Size:** large
**Created:** 2026-11-04 10:20:07 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-167][1] | Deploy-key wording work in _sync_logs.py/ssh_agent.py; bead sync worker changes must not collide |
| related | [bead:sase-1r5.1][2] | Epic that added the shared CredentialRetry policy this task extends |
| related | [bead:sase-1r5.1.5][3] | Phase whose PROPOSED FOLLOW-UP notes #1-#4 name these four sites |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-167/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1r5/sase-1r5.1.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1r5/sase-1r5.1.5.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Extend the SSH publickey credential-retry policy that epic sase-1r5.1 added
(`src/sase/git_credential_retry.py`: `CredentialRetry`, `LAUNCH_CREDENTIAL_RETRY_BUDGET`,
`BACKGROUND_CREDENTIAL_RETRY_BUDGET`, kill switch `SASE_GIT_CREDENTIAL_RETRY_MAX_SECONDS`)
to the git network call sites that never consult sase-core's retryability classifier.
During an incident like GitHub's 2026-11-04 one, these sites still fail on the first
transient `Permission denied (publickey)`. Phase sase-1r5.1.5 proposed all four
(notes #1-#4 on that bead):

1. `src/sase/sdd/_sidecar_git.py` `push_sidecar`: runs `run_sdd_git(..., check=True)`
   with no retry or classifier, so the sidecar-init push fails at once with
   `SddMaterializationError`. User-visible.
2. `src/sase/axe/runner_workspace_sidecar.py`: the `default_git_runner` fetch/merge/push
   calls (`_run_sidecar_push`, `decide_sidecar_publication_after_push`) retry only
   divergence, never auth. Sidecar publication and safety checks fail at once.
   User-visible in AXE runs.
3. Host finalizer pushes in `src/sase/vcs_provider/plugins/_git_commit_dispatch.py`
   (`_push_with_retry`, `_push_current_branch_with_rebase_retry`): they retry only
   branch collisions and remote movement, so a denial aborts the stitch landing push.
   User-visible.
4. The bead sync worker (`src/sase/bead/_sync_worker_run.py`): it retries only push races
   (`is_retryable_push_race`). A denial fails that sync pass, but the next tick recovers
   it, so this is a delayed sync rather than an abort. Lowest priority; the worker may
   decline it with a recorded reason.

For each site, classify the failure with `classify_failure_retryability` (the git
operation kind). On `RETRYABILITY_VERDICT_CREDENTIAL_UNCONFIRMED`, consult one
`CredentialRetry` per logical operation and keep git's original stderr first, appending
`failure_suffix()`. Choose the budget per site. Turn-end finalizer pushes and AXE
background work probably want the background budget, and only launch-blocking work
should take the 110s launch budget. Never sleep while holding a lock or admission permit.
Follow the adopted examples in `sdd/_store_clone_remote.py`, `sdd/_git_network.py`, and
`workspace_provider/_lease_git.py`, including their tests (ssh shim in
`tests/sdd_store/test_sidecar_clone_retry_credentials.py`). Reset
`sase.git_credential_retry._EXHAUSTED_HOSTS` in tests. Update the budget list in
`docs/reference/agents/service-host.md` and `docs/contribute/sdd-storage.md`.


Epic sase-1r5.1's plan scoped adoption to call sites that already consult the
classifier (SDD store clone, SDD network git, operational-lease fetch). Its inventory
marked these non-classifier sites out of scope and had phase docs-and-followups record
them as proposed follow-ups.

## Notes

[2026-11-05T00:16:58Z · sase-1r8.land] RELATED (handoff from epic sase-1r8, proposed by phase sase-1r8.6 note #2; recorded by sase-1r8.land 2026-11-04): consider the agents_sync publication pull/push as a fifth credential-retry site. During GitHub's 2026-11-04 incident the background agent_publication job logged about 57 'Permission denied (publickey)' entries. Sites: src/sase/agents_sync/_git_sync_ops_git.py pull_agents_rebase, the push steps in src/sase/agents_sync/_commit_publication_transaction_engine.py / _commit_publication_transaction_retry.py / git_sync_transaction.py, and _publication_state_repair_push.py. Constraint from the sase-1r8 plan: these run inside the sidecar-lock-holding publication transaction, so never sleep under the lock. Either classify and fail fast (the job's 5-minute cadence already retries; the drain now reports failure_scope=repository and retains hints), or retry only outside the lock. Use the background budget, never the launch budget.

## Lineage

```mermaid
flowchart TD
    n0["sase-1r7: Adopt SSH publickey credential retries in sidecar push, AXE sidecar runner, finalizer pushes, and bead sync [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:183][1] | Check whether publication SSH errors are tracked | 3 |
| read-by | [agent:research.3a.cdx][2] | Independently assess high-impact task candidates and current evidence | 2 |
| read-by | [agent:research.3a.gem][3] | Detailed candidate evaluation for top 10 task beads | 1 |
| read-by | [agent:research.3a.grk][4] | Need details of high-evidence product and CI candidate task beads for impact ranking | 1 |
| read-by | [agent:research.4a.gem][5] | investigate SSH retry bead | 2 |
| read-by | [agent:sase-1r8.land][6] | Triage sase-1r8.6 PROPOSED FOLLOW-UP that names this bead | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.183/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.gem/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1r8.land/README.md

<!-- sase:referenced-by:end -->
