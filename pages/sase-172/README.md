# Bead: sase-172 — test\_load\_launchable\_prunes\_provider\_mismatched\_prefix: provider-mismatch pruning drops the genuine bare-git #git:otherproj entry

[Bead Pages](../README.md) / sase-172

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-16n.11.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-16n.11.land.md) · **Size:** large
**Created:** 2026-09-23 13:55:32 EDT · **Closed:** 2026-11-17 11:03:46 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-13v][1] | Earlier retry/visual lane task; unrelated root cause, listed only as prior MRU-adjacent lane history |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13v/README.md

<!-- sase:links:end -->

## Description

Deterministic failure of a VCS-MRU pruning test on clean master, proposed by sase-16n.11.3 and re-verified by the sase-16n.11 land agent. Evidence and narrowing are in the CI-failure section below.

---

\## CI failure

- **Node:** `tests/test_vcs_xprompt_mru_pruning.py::test_load_launchable_prunes_provider_mismatched_prefix`

Proposed by phase bead sase-16n.11.3 (epic sase-16n.11, PROPOSED FOLLOW-UP note #1): the test fails on a clean tree and is unrelated to the project-tag display fixes.

Re-verified by the sase-16n.11 land agent at master 848a90a1b (workspace sase_34):

    .venv/bin/python -m pytest -q -p no:cacheprovider "tests/test_vcs_xprompt_mru_pruning.py::test_load_launchable_prunes_provider_mismatched_prefix"
    AssertionError: assert ['#gh:sase'] == ['#gh:sase', '#git:otherproj']

Deterministic (fails on every run, serially). Not caused by the project-tag epics: it fails the same way with the current venv at 3844ed83d, 2b883ef01, and every sase-16n commit checked (19895a01b, eea59a651, 3bf3b998a, 394a53b6d, 4f1177f2c). Those runs used a detached worktree with PYTHONPATH=<worktree>/src.

Narrowed down: wrapping the four pruning predicates in `load_launchable_vcs_xprompt_mru_pairs` (src/sase/history/vcs_xprompt_mru.py) shows `_vcs_prefix_provider_mismatched` prunes BOTH `#git:gh_sase-org__sase` (expected) and `#git:otherproj` (unexpected). The test monkeypatches `sase.workspace_provider.detect_workflow_type` to return "git" for otherproj, so either the detection is not going through that patch or `_workflow_and_ref_for_prefix` parses `#git:otherproj` into a different workflow type. The second is suspected: it iterates `get_ref_patterns()`, whose order depends on the installed provider plugins (sase-github is installed from the linked checkout here). The exact root cause is not yet pinned down, so it may depend on the host or plugin setup.

## Notes

[2026-09-23T18:00:12Z · sase-16n.11.land] The 'related bead:sase-13v' artifact link on this task was added by mistake by the sase-16n.11 land agent: sase-13v is about the retry-e2e visual lane and has nothing to do with this MRU pruning failure. Ignore it. 'sase artifact link rm -R related bead:sase-13v bead:sase-172' fails with 'validation: observed_operation_ids must not be empty', so the link could not be removed.

[2026-11-17T16:03:46Z · 1dg] Backlog triage: fixed by 45bcf6fe39 (2026-11-04) "test(false-red): fix keymap warmup, vcs mru mock, ipc socket path"; the node passes at HEAD df06821acc.

## +1 Evidence

> **+1** by `sase-1eq.3.1.land` · 2026-10-03 05:02:06 EDT
> **Observed since:** 2026-10-03 04:48:26 EDT
>
> Proposed by sase-1eq.3.1.3 note 1 (formerly tests/test_vcs_xprompt_mru_pruning.py, now tests/test_vcs_macro_mru_pruning.py): independently reproduced on clean master 0676975ef3 after just install, both in the 157-test proposal-verification batch and a fresh serial rerun. test_load_launchable_prunes_provider_mismatched_prefix returns [#gh:sase], expected [#gh:sase, #git:otherproj], exactly the pre-rename failure in this task. This task predates epic sase-1eq.3.1 by nine days; note 1 characterized its full-suite pass as order dependence, so preserve that observation too. No new task.

> **+1** by `sase-1eq.4.1.land` · 2026-10-03 12:12:28 EDT
> **Observed since:** 2026-10-03 11:38:57 EDT
>
> Independent repro while landing sase-1eq.4.1 (proposed by phase sase-1eq.4.1.5 note #4): tests/test_vcs_macro_mru_pruning.py::test_load_launchable_prunes_provider_mismatched_prefix fails deterministically at master 9f8c4c529e and on pre-epic base e847b082c2 (targeted pytest -n 8 run in a scratch worktree), so it predates and is unrelated to sase-1eq.4.1.

> **+1** by `sase-1eq.land` · 2026-10-05 10:09:11 EDT
> **Observed since:** 2026-10-05 09:12:04 EDT
>
> Relayed from sase-1eq.2 PROPOSED FOLLOW-UP #1 and re-reproduced by sase-1eq.land on 2026-10-05 at sase 17c2907d3b (file renamed to tests/test_vcs_macro_mru_pruning.py): a serial raw pytest run still fails with assert ['#gh:sase'] == ['#gh:sase', '#git:otherproj'], and unsetting every SASE_* env var does not change it. Narrowing: the same node PASSED inside the governed sase tool run check full-suite escalation (ToolRun 51278da441aaf76a90201ed609b54b59, 52669 passed), so the result depends on test order or process state, not only on host plugins.

> **+1** by `sase-1kx.land` · 2026-10-14 09:21:42 EDT
> **Observed since:** 2026-10-14 09:11:04 EDT
>
> Landing triage of sase-1kx.1 proposal #2: phase independently observed test_load_launchable_prunes_provider_mismatched_prefix returning only #gh:sase on both dirty tree and clean master 8e00f6d211. Same node and pruning loss as this task (now tests/test_vcs_macro_mru_pruning.py). No new task; stale-core attribution remains a hypothesis, not a confirmed root cause.

## Lineage

```mermaid
flowchart TD
    n0["sase-172: test_load_launchable_prunes_provider_mismatched_prefix: provider-mismatch pruning drops the genuine bare-git #git:otherproj entry [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.cld][1] | Verify deterministic MRU pruning failure reproduced in isolation on master; read narrowing | 1 |
| read-by | [agent:research.3a.gem][2] | Detailed candidate evaluation for top 10 task beads | 1 |
| read-by | [agent:sase-1ra.5][3] | need full detail | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.gem/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ra.5/README.md

<!-- sase:referenced-by:end -->
