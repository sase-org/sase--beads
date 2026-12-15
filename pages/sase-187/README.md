# Bead: sase-187 — sase-core sidecar\_publication classify\_push\_failure treats a '\[remote rejected\] ... cannot lock ref' push race as unknown\_failure

[Bead Pages](../README.md) / sase-187

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0r4--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0r4.md) · **Size:** small
**Created:** 2026-09-24 15:33:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-167][1] | Sibling classifier gap: sase-167 covers deploy-key credential refusals in the same sase-core retryability and bead _sync_logs classifiers; a fix there should touch the same matchers |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-167/README.md

<!-- sase:links:end -->

## Description

Rust-core push-race classifier gap: the shared classifier does not recognize the server-side ref-lock race form, so launch-time sidecar publication does not integrate and retry.

---

\## Bug

- **Location:** `crates/sase_core/src/sidecar_publication (classify_push_failure) in the sase-core repo`

Feed `classify_push_failure` (via `decide_sidecar_publication_after_push`) the exact push
output that GitHub returned when a concurrent push moved the ref between advertisement and
update:

    ! [remote rejected] main -> main (cannot lock ref 'refs/heads/main': is at bd35e42 but expected b4b58c9)
    error: failed to push some refs to 'github.com:sase-org/sase--beads.git'

It only recognizes `non-fast-forward`, `fetch first`, and `updates were rejected because
the remote contains work`, so this output is classified `unknown_failure` (not retryable)
instead of integrate-and-retry. The same output with `incorrect old value provided` in
place of `cannot lock ref` is the other server-side phrasing. Non-race `[remote rejected]`
forms (pre-receive hook declined, protected branch, permission denied) must stay fatal, so
the marker match must be `[remote rejected]` together with one of the two race phrasings,
never `[remote rejected]` alone.

Found while fixing the sase-17p.5 commit-finalizer failure (plan
`202609/commit_finalizer_push_race_recovery.md`), where the same gap in the Python bead
sync worker classifier (`_is_non_fast_forward_rejection` in
`src/sase/bead/sync_worker.py`) turned a benign bead-store push race into a failed agent.
That change fixed the Python classifiers in place with one shared helper,
`is_retryable_push_race` in `src/sase/sdd/_push_race.py`, used by the bead sync worker and
by `is_agents_non_fast_forward` in `src/sase/agents_sync/git_sync_ops.py`.


Launch-time sidecar publication driven by the Rust core policy fails outright on a lost
server-side ref-lock race instead of integrating and retrying within its attempt budget.
Under multi-agent load (several agents pushing sidecar repos within seconds of each other)
this is the same transient failure that failed sase-17p.5.

Remediation: add the `[remote rejected]` + (`cannot lock ref` | `incorrect old value
provided`) match to `classify_push_failure` in
`crates/sase_core/src/sidecar_publication` with a unit test (plus a negative case for a
hook decline), then move the Python push-race classification onto the core binding. The
Python helper `is_retryable_push_race` (`src/sase/sdd/_push_race.py`) should eventually be
absorbed by the core classifier and deleted. Per the Rust core boundary this needs the
sase-core change, binding update, and a `sase-core-revision.txt` pin bump in sase.

## References

- [plan:202609/commit\_finalizer\_push\_race\_recovery.md](https://github.com/sase-org/sase--plans/blob/main/202609/commit_finalizer_push_race_recovery.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-187: sase-core sidecar_publication classify_push_failure treats a '[remote rejected] ... cannot lock ref' push race as unknown_failure [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0r4--code][1] | Verify the created task bead reads correctly before finishing | 2 |
| read-by | [agent:research.3a.grk][2] | Need CI-green phase closeout plus remaining high-impact candidates and install-canary drafts to judge conflict and priority | 1 |
| read-by | [agent:research.6j.cld][3] | Evaluating bug task beads for ranked fix list | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0r4.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md

<!-- sase:referenced-by:end -->
