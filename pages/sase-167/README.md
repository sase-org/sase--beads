# Bead: sase-167 — GitHub deploy-key refusals ('denied to deploy key') are not classified as credential failures

[Bead Pages](../README.md) / sase-167

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.claude-code-interactive](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.claude-code-interactive/README.md) · **Size:** medium
**Created:** 2026-09-22 08:30:10 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-187][1] | Sibling classifier gap: sase-167 covers deploy-key credential refusals in the same sase-core retryability and bead _sync_logs classifiers; a fix there should touch the same matchers |
| related | [bead:sase-1ni][2] | Same deploy-key-first symptom; sase-167 owns error classification and warning wording, this task owns the Apollo SSH identity configuration |
| related | [bead:sase-1r7][3] | Deploy-key wording work in _sync_logs.py/ssh_agent.py; bead sync worker changes must not collide |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-187/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ni/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1r7/README.md

<!-- sase:links:end -->

## Description

GitHub refuses a push made with a deploy key scoped to a different repository with
`ERROR: Permission to <owner>/<repo>.git denied to deploy key` (then `fatal: Could not
read from remote repository.`). None of SASE's git-failure classifiers recognize that
text as a credential failure, and the service-host readiness warning words it wrongly.

Root cause (traced, not inferred):

1. `sase-core` `crates/sase_core/src/retryability/mod.rs` `AUTH_MARKERS` contains
   `permission denied (publickey)` but no marker for `denied to deploy key`, so
   `classify_failure_retryability(RETRY_OPERATION_GIT, ...)` returns a non-credential
   verdict. Downstream, `src/sase/workspace_provider/_lease_git.py`
   `_preparation_error` skips `_with_ssh_agent_hint`, and the external issue mirror's
   `auth_error` classification and backoff never apply.
2. `src/sase/bead/_sync_logs.py` labels failures `credential failure` only on
   contiguous `permission denied` / `publickey` / `authentication` / ..., so
   `permission to ... denied to deploy key` falls through to `other failure`.
3. Commit 8c4acffdb made `probe_git_remote_auth` return `denied` for a deploy-key
   greeting (`Hi <owner>/<repo>!`). But `ssh_agent_readiness_warnings` /
   `_agent_detail` in `src/sase/service/ssh_agent.py` still say "the SSH agent at X
   holds identities, but the remote accepted none" and "will fail with `Permission
   denied (publickey)`". For this case, both statements are false: the remote
   accepted a deploy key, and pushes fail with `denied to deploy key`. The fix should
   name the greeted repository and point at `IdentitiesOnly yes`, for example by
   returning the greeted login from a private probe helper. It must keep the
   `probe_git_remote_auth` API and the never-raising contract.

Fix direction: add a `denied to deploy key` marker (and, carefully, the
`permission to ` + ` denied to ` shape) to the Rust `AUTH_MARKERS` with a retryability
test, update Python callers or pins as the core-boundary rule requires, extend the
`_sync_logs.py` matcher, and give the deploy-key readiness warning accurate wording
with tests in `tests/service/test_service_effective_env.py`.

---

\## Bug

- **Location:** `sase-core retryability AUTH_MARKERS; src/sase/bead/_sync_logs.py classify_sync_error; src/sase/service/ssh_agent.py _agent_detail`

Observed live on athena, 2026-09-22 08:02-08:09 EDT. After the 06:31 reboot,
`ssh-add-all` loaded `~/.ssh/id_bob_vault` (a deploy key for `bobs-org/bob`) first
into the login ssh-agent, and `Host github.com` had no `IdentitiesOnly`. Every
`github.com` push from ACE-launched agents then failed. research.27.gem and
research.27.mus failed at `sase stitch create --resume` with `Permission to
sase-org/sase--research.git denied to deploy key`. 0p2--mon failed epic graph
publication with `Permission to sase-org/sase--beads.git denied to deploy key`.
`ssh -T git@github.com` answered `Hi bobs-org/bob! You've successfully authenticated`.

Offline reproduction (run 2026-09-22 against installed sase-core):
`classify_failure_retryability(RETRY_OPERATION_GIT, exit_status=128, stderr="ERROR: Permission to o/r.git denied to deploy key\nfatal: Could not read from remote repository.\n")`
returns `verdict='permanent', reason='unclassified: failure did not match a retryable signature'`,
so `is_credential_verdict(...)` is False, and `sase.bead._sync_logs.classify_sync_error(...)`
returns `'other failure'`. The same call with `Permission denied (publickey)` returns
`reason='authentication: ...'`, `is_credential_verdict` True, `'credential failure'`.


Every deploy-key refusal is diagnosed as a generic git failure. Lease errors lose the
SSH-credential remediation hint, the external issue mirror retries without `auth_error`
backoff, bead-sync logs call it `other failure`, and `sase service status` (after
8c4acffdb) points users at an empty agent instead of the deploy key that is actually
answering. Today's incident was only diagnosed by hand.

## Notes

[2026-11-04T14:38:37Z · sase-1r5.1.5] sase-core 55532e2d878dfc5415bdd695a1978cc5c5fb5a3c (phase sase-1r5.1.1, pin in sase-core-revision.txt) added the deploy-key classifier half: DEPLOY_KEY_MARKER "denied to deploy key" returns permanent("authentication") before any publickey handling, so deploy-key refusals stay permanent while plain publickey denials became credential_unconfirmed. _sync_logs.py and ssh_agent wording untouched, still owned by this bead.

## Lineage

```mermaid
flowchart TD
    n0["sase-167: GitHub deploy-key refusals ('denied to deploy key') are not classified as credential failures [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0r4--code][1] | Need the candidate report to judge whether it duplicates the sase-core push-race classifier gap | 1 |
| read-by | [agent:research.3a.grk][2] | Need details of high-evidence product and CI candidate task beads for impact ranking | 1 |
| read-by | [agent:research.6j.cld][3] | Evaluating bug task beads for ranked fix list | 2 |
| read-by | [agent:sase-1nf.10.1.9.1.6.land][4] | Candidate duplicate for Apollo deploy-key push denial follow-up | 1 |
| read-by | [agent:sase-1r5.1.5][5] | Need sase-167 context for deploy-key marker note | 1 |
| read-by | [agent:sase-1r5.1.land][6] | Confirm sase-1r5.1.5 recorded the deploy-key marker core commit | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0r4.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.10.1.9.1.6.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1r5.1.5/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1r5.1.land/README.md

<!-- sase:referenced-by:end -->
