# Bead: sase-ot — tests/test\_force\_reuse\_launch\_seam.py: 2 tests assert a segment\_extra\_env kwarg that launch\_query only passes when it is not None

[Bead Pages](../README.md) / sase-ot

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-2z.split\_file.src.sase.ace.tui.proc\_observer.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-2z.split_file.src.sase.ace.tui.proc_observer.0/README.md) · **Size:** small
**Created:** 2026-08-17 15:57:07 EDT · **Closed:** 2026-08-17 16:44:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ng][1] | in-progress task/epic retiring the dead ACE in-process launch bodies. Not a duplicate: sase-ng is about production/test divergence in the proc_callable seam, this is a plain call-signature mismatch. Named because sase-ng's +1 evidence ci... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ng/README.md

<!-- sase:links:end -->

## Description

Two tests fail deterministically on clean master HEAD 30077550b (verified with `git stash -u`, so no working-tree diff is involved):

  FAILED tests/test_force_reuse_launch_seam.py::test_plain_sase_run_without_request_sidecar_still_rejects_forced_reuse
  FAILED tests/test_force_reuse_launch_seam.py::test_sidecar_without_authorization_still_rejects_forced_reuse
  2 failed, 5 passed in 2.31s

ROOT CAUSE (precise). Both tests funnel through the `_run_launch_query_unauthorized` helper, whose final assertion is tests/test_force_reuse_launch_seam.py:227:

    mock_launch.assert_called_once_with(prompt, segment_extra_env=None)

Production never makes that call. src/sase/main/query_handler/_launch.py:112-115 branches on the value instead of always passing it:

    if segment_extra_env is not None:
        results = launch_agents_from_cwd(query, segment_extra_env=segment_extra_env)
    else:
        results = launch_agents_from_cwd(query)

On the unauthorized path there is no force-reuse plan, so `segment_extra_env` keeps its `None` initializer (_launch.py:82) and the else branch runs. The mock therefore records `launch_agents_from_cwd('%id:!foo\nDo work')` while the test expects the kwarg form:

    E  AssertionError: expected call not found.
    E  Expected: launch_agents_from_cwd('%id:!foo\nDo work', segment_extra_env=None)
    E    Actual: launch_agents_from_cwd('%id:!foo\nDo work')

The five passing tests in the file all take the authorized path, where `segment_extra_env` is a real dict and the kwarg branch runs — which is why the file is only half red.

PROVENANCE: both the assertion and the branch arrived in dc4ca2057 ('fix(agent): restore forced agent-name-reuse launches for Agents-tab `,x` kill-and-edit'), the second-most-recent commit on master.

SCOPE: decide which side is authoritative and make the two agree. Either drop the branch and always pass `segment_extra_env=segment_extra_env` (simplest; `launch_agents_from_cwd` already accepts `None` on the authorized path when a plan carries no segment envs — confirm that first), or relax the helper's assertion to `assert_called_once_with(prompt)` for the unauthorized case. Do not paper over it by asserting on `call_args[0]` only; the point of the assertion is that the untouched, still-`!` prompt reaches child validation unchanged.

IMPACT: every agent's mandatory `just check` is red at the test stage for a diff unrelated to launch seams. Discovered while running the scoped test lane for an unrelated split of src/sase/ace/tui/proc_observer.py.

## Notes

[2026-08-17T19:57:28Z · toobig-2z.split_file.src.sase.ace.tui.proc_observer.0] RELATED: sase-ng — in-progress task/epic retiring the dead ACE in-process launch bodies. Not a duplicate: sase-ng is about production/test divergence in the proc_callable seam, this is a plain call-signature mismatch. Named because sase-ng's +1 evidence cites the same kill_and_edit_force_reuse plan that landed dc4ca2057, so a worker there will be reading the same force-reuse launch path.

[2026-08-17T20:44:55Z · sase-op.land--1] RESOLVED UPSTREAM — verified by the sase-op land agent. Commit 13e9ccbc9 ('fix(agent): consume force-reuse plans on the durable launch path', SASE_BEAD=sase-ng.1.1, landed on origin/master 2026-08-17 16:19 EDT) took the second remediation this bead's SCOPE proposed: the shared unauthorized-path helper now asserts mock_launch.assert_called_once_with(prompt) (tests/test_force_reuse_launch_seam.py:393) instead of the kwarg form, while src/sase/main/query_handler/_launch.py keeps its 'if segment_extra_env is not None' branch at lines 114-115. The assertion's intent is preserved: the untouched, still-'!' prompt is still asserted positionally as reaching child validation unchanged. VERIFICATION: fast-forwarded workspace sase_13 to HEAD 23180476f and ran both named nodes by name -- test_plain_sase_run_without_request_sidecar_still_rejects_forced_reuse and test_sidecar_without_authorization_still_rejects_forced_reuse -- '2 passed in 1.97s'; the whole file plus the glossary suites: '29 passed in 2.58s'. Closing rather than leaving READY so this does not consume a TaskTriage launch for work already done; reopen with 'sase bead open sase-ot' if the nodes regress.

[2026-08-25T22:03:12Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ng

## +1 Evidence

> **+1** by `sase-oc.land` · 2026-08-17 16:13:33 EDT
> **Observed since:** 2026-08-17 15:40:48 EDT
>
> Independently reproduced by the sase-oc land agent (workspace sase_12, 2026-08-17): 'just check' escalated to the full suite and failed only on these two nodes (2 failed, 32630 passed, 12 skipped). Re-ran tests/test_force_reuse_launch_seam.py with my working tree stashed and got the same 2 failed / 5 passed on clean master, confirming the failure is independent of the shell-completion diff being landed.

> **+1** by `sase-op.land--1` · 2026-08-17 16:40:22 EDT
> **Observed since:** 2026-08-17 16:37:30 EDT
>
> Independently reproduced by the sase-op (glossary command) land agent in workspace sase_13 on 2026-08-17. Full 'just check-full' at master HEAD 6ac274be5 plus my 5-file glossary land diff (Justfile, docs/xprompt.md, src/sase/glossary/render.py, src/sase/glossary/resolution.py, tests/test_glossary_resolution.py) failed only on these two nodes: '2 failed, 32619 passed, 13 skipped in 698.06s'; every lint gate including symvision passed. Re-ran 'pytest tests/test_force_reuse_launch_seam.py -x -q' directly and got the same AssertionError at tests/test_force_reuse_launch_seam.py:227 (Expected launch_agents_from_cwd('%id:!foo\nDo work', segment_extra_env=None), Actual launch_agents_from_cwd('%id:!foo\nDo work')). None of my 5 changed files are in the import closure of src/sase/main/query_handler/_launch.py, and 'git show dc4ca2057:tests/test_force_reuse_launch_seam.py' already carries the mismatched assertion at line 227 while 'git show dc4ca2057:src/sase/main/query_handler/_launch.py' lines 112-115 already carry the branch, confirming the file landed self-inconsistent in dc4ca2057. IMPACT: this is now the second unrelated epic landing (after sase-oc) whose mandatory check-full is red solely on these two nodes.

## Lineage

```mermaid
flowchart TD
    n0["sase-ot: tests/test_force_reuse_launch_seam.py: 2 tests assert a segment_extra_env kwarg that launch_query only passes when it is not None [closed]"]
```
