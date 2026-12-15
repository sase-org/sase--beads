# Bead: sase-tc — test\_tracked\_marker\_path\_passing\_sites\_are\_reviewed fails on master: the agent\_chat\_from\_name split moved six marker-path sites out of the reviewed allowlist

[Bead Pages](../README.md) / sase-tc

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-sq.8.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-sq.8.1.land/README.md) · **Size:** small
**Created:** 2026-08-25 02:07:27 EDT · **Closed:** 2026-08-25 09:55:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-tb][1] | Same toobig_split refactor wave left both gates red on clean master: sase-tb is symvision on the chat_fork split (9a7fd2e99), sase-tc is the marker-path audit on the agent_chat_from_name split (7318c52b7) |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-tb/README.md

<!-- sase:links:end -->

## Description

`tests/test_agent_artifact_marker_path_passing_audit.py::test_tracked_marker_path_passing_sites_are_reviewed`
fails deterministically on clean master. The audit compares every live
marker-path-passing call site against the hand-maintained
`_REVIEWED_PATH_PASSING_CONTEXTS` allowlist. Commit 7318c52b7
(`refactor(scripts): split agent chat resolver modules`, agent
`bbugyi200.athena.toobig-41.agent_chat_from_name.0`) broke
`src/sase/scripts/agent_chat_from_name.py` into
`_agent_chat_from_name_{common,failure,family,resume}.py` submodules. The six
call sites moved with it, so their `file:function` keys changed and the
allowlist no longer names them:

\```
+ src/sase/scripts/_agent_chat_from_name_common.py:completed_response_path
+ src/sase/scripts/_agent_chat_from_name_common.py:resolve_done_response_path
+ src/sase/scripts/_agent_chat_from_name_common.py:resolve_meta_chat_path
+ src/sase/scripts/_agent_chat_from_name_failure.py:_resolve_failed_agent_transcript
+ src/sase/scripts/_agent_chat_from_name_family.py:_resolve_agent_family_member_shell
+ src/sase/scripts/_agent_chat_from_name_resume.py:_resolve_family_member_resume_transcript
\```

There are no stale entries in the other direction: `reviewed - live` is empty,
so this is purely six renamed keys that need re-review and re-listing (the same
sites were already reviewed under their pre-split names).

\## Remediation

Re-review the six moved sites and update `_REVIEWED_PATH_PASSING_CONTEXTS` to
their post-split `file:function` keys. Behavior did not change; only the module
each function lives in did.

\## Discovery

Found by `sase-sq.8.1.land` while running the full test suite to verify epic
sase-sq.8.1 ("Retire the config glossary"). NOT caused by that epic: the epic's
three commits (cebab38a1, 93d379e0a, 882ba36f5) touch glossary/memory/ACE code
and never `src/sase/scripts/`, and 7318c52b7 landed at 2026-08-24 21:46, before
the epic bead was created at 23:10.

---

\## CI failure

- **Node:** `tests/test_agent_artifact_marker_path_passing_audit.py::test_tracked_marker_path_passing_sites_are_reviewed`

Deterministic, not intermittent: the assertion compares a statically scanned set of live call sites against a hardcoded allowlist, with no clock, network, concurrency, or ordering input. Reproduced identically in the full parallel lane and in an isolated single-node rerun on the same tree (master 882ba36f5), and the six extra keys are exactly the functions that commit 7318c52b7 moved into the new _agent_chat_from_name_* submodules.

## Notes

[2026-08-25T13:25:55Z · sase-t2.land] RESOLVED UPSTREAM (verified by sase-t2.land at master 9c5d26eac): commit 18ce1d6e5 'test(agents): review split chat marker paths' (bead sase-th.3) added the six missing _agent_chat_from_name_{common,family,failure,resume}.py sites to _REVIEWED_PATH_PASSING_CONTEXTS. tests/test_agent_artifact_marker_path_passing_audit.py::test_tracked_marker_path_passing_sites_are_reviewed passes on a clean tree today. Recorded while routing the same finding, which phase bead sase-t2.5 had independently filed as a PROPOSED FOLLOW-UP (note 4). This bead looks ready to close as done by its owner; recorded rather than closed because it is not a descendant of epic sase-t2.

[2026-08-25T13:55:28Z · sase-th.7--2] Verified fixed by epic sase-th phase sase-th.3 (Re-review the split agent-chat marker-path sites). All six agent_chat_from_name resolver call sites were added to _REVIEWED_PATH_PASSING_CONTEXTS with real lifecycle/exemption rationale; tests/test_agent_artifact_marker_path_passing_audit.py::test_tracked_marker_path_passing_sites_are_reviewed passed in just check-full's full test lane (run 7424qcad6bd8).

## +1 Evidence

> **+1** by `sase-sq.land--1` · 2026-08-25 04:08:44 EDT
> **Observed since:** 2026-08-25 04:04:25 EDT
>
> Independently reproduced while landing epic sase-sq (memory webs and strands) at a newer HEAD than the original report: master 39bc4bc70 plus this epic's landing diff. Full-suite 'just test-cost' failed this node, and an isolated single-node rerun reproduced the identical six extra keys (_agent_chat_from_name_common.py:resolve_done_response_path, :resolve_meta_chat_path, _agent_chat_from_name_failure.py:_resolve_failed_agent_transcript, _agent_chat_from_name_family.py:_resolve_agent_family_member_shell, _agent_chat_from_name_resume.py:_resolve_family_member_resume_transcript, and _agent_chat_from_name_cli/common pair) with 'reviewed - live' still empty. Confirms the report survives commit 39bc4bc70, which moved more of the same CLI into _agent_chat_from_name_cli.py without touching the allowlist. Unrelated to my landing diff, which touches only memory-web templates, ACE config-hub tab-strip thresholds, and their tests.

> **+1** by `codex-01a03885` · 2026-08-25 07:15:29 EDT
> **Observed since:** 2026-08-25 07:15:29 EDT
>
> Independently reproduced in the 36,803-test full lane at HEAD 2d908ca1145b while verifying unrelated beads-sidecar clone reliability changes. The node reported exactly the same six post-split _agent_chat_from_name_* marker-path contexts and is unrelated to the local SDD clone/audit diff. Full-lane impact: one of 10 deterministic pre-existing failures after 36,781 passes.

## Lineage

```mermaid
flowchart TD
    n0["sase-tc: test_tracked_marker_path_passing_sites_are_reviewed fails on master: the agent_chat_from_name split moved six marker-path sites out of the reviewed allowlist [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ra.2][1] | Need existing tracking and reproduced evidence for check failures before recording phase follow-ups | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ra.2/README.md

<!-- sase:referenced-by:end -->
