# Bead: sase-1t4 — Finalizer provenance\_id exceeds core's 160-byte bound for long config-layer paths

[Bead Pages](../README.md) / sase-1t4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1t2.8.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t2.8.1.land/README.md) · **Size:** small
**Created:** 2026-11-16 14:18:22 EST · **Closed:** 2026-12-12 21:47:50 EST

## Description

Discovered by the sase-1t2.8.1 land agent while running the epic's finalizer canaries
(tests/fakey/test_agent_hijack_canary.py) with raw pytest under the long SASE agent TMPDIR.

Root cause: src/sase/finalizers/config.py:_primary_provenance_id (and the twin
catalog.py:_provenance_id) builds each finalizer instance's provenance_id as
`<layer>:<absolute config path>`. sase-core finalizer/selection.rs validates
`provenance_id` with validate_optional_bounded_text(..., FINALIZER_PROVENANCE_MAX_LEN=160)
(introduced in 09576c3a "add shared finalizer protocol"). When the absolute path of the
config layer that declares a finalizer instance is longer than ~150 bytes, every prompt
selecting that finalizer fails at plan resolution with
`FinalizerPlanError: invalid finalizer plan: provenance_id must be nonblank and at most 160 bytes`,
the agent run FAILS before the provider starts, and the workspace is held.

Fix direction: produce a bounded, deterministic provenance id (e.g. keep the layer
name and elide the head of the path, or layer + short path digest) on every Python
producer so plan wire, catalog, and plan.py:301 comparison stay consistent; or move the
bounding into sase-core so all callers share it. Add a regression test with a >160-byte
layer path.

---

\## Bug

- **Location:** `src/sase/finalizers/config.py:_primary_provenance_id; src/sase/finalizers/catalog.py:_provenance_id; sase-core crates/sase_core/src/finalizer/selection.rs FINALIZER_PROVENANCE_MAX_LEN`

In a sase checkout: `TMPDIR=/home/bryan/.cache/sase/tmp/agent-tmp/gh_sase-org__sase-ws0-261116_041043 .venv/bin/python -m pytest -q tests/fakey/test_agent_hijack_canary.py -k without_handoff`
fails (fakey barrier never starts; workflow log shows the FinalizerPlanError). The
provenance id there was 183 bytes:
`local:<TMPDIR>/pytest-of-bryan/pytest-4/home-d8s435nf/.local/state/sase/workspaces/primary-ed36faba/primary_3/sase.yml`.
The same test passes with `TMPDIR=/tmp/lc` and under tools/run_pytest (which redirects
TMPDIR to /var/tmp/sase-<hash>), so the default test lanes do not catch it.


Any project or user whose sase.yml (or other finalizer-declaring config layer) lives at
an absolute path over ~150 bytes cannot run agents with that finalizer: the turn fails
before the provider runs and holds its workspace. Rare for typical paths (~80 bytes) but
silent and total when hit; raw-pytest runs of finalizer-configured fakey tests in SASE
agent environments also fail for this reason.

## Notes

[2026-12-13T02:47:50Z · sase-1xe.land] Phase 4, cfd151bd45 and sase-core 31721671: provenance ids stay within 160 bytes, and ids that already fit are unchanged

## +1 Evidence

> **+1** by `sase-1t2.11.1.land` · 2026-11-17 04:15:39 EST
> **Observed since:** 2026-11-17 03:44:42 EST
>
> Independent reproduction by the sase-1t2.11.1 land agent on sase HEAD 346d84ce32 (2026-11-17): raw pytest of tests/fakey/test_agent_hijack_canary.py under the SASE agent TMPDIR fails test_finalizing_latch_suppresses_staged_pipe_then_continues_same_workspace and test_finalizing_latch_without_handoff_moots_and_keeps_real_outcome (fakey model barrier never starts; error_report.md shows 'invalid finalizer plan: provenance_id must be nonblank and at most 160 bytes'; the project-layer provenance id 'project:<TMPDIR>/.../workspaces/primary-42ed5dd0/primary_3/sase.yml' measured 185 bytes). The same 6-test file passes with TMPDIR=/tmp/lc1t2. Phase agents sase-1t2.11.1.2 (note 3, witness 0297c0b9e7f93a8615f576f01f20e711) and sase-1t2.11.1.6 recorded this canary as KNOWN; it is unrelated to the monitor hijack epic.

> **+1** by `sase-1w3.land` · 2026-12-01 16:58:11 EST
> **Observed since:** 2026-12-01 16:51:16 EST
>
> Proposing bead sase-1w3.1 note #2: ToolRun 8539fbb21e2974eeb8d879e4c4e88299 again times out before model.started and moot-model.started in the same two finalizing_latch canaries named in this task, under a long .cache agent TMPDIR. One is classified KNOWN. At current HEAD 5c1291d83d both provenance producers still concatenate the complete config path unbounded. Recording the repeated impact on this exact existing canary/path report; the retained outer pytest log does not expose the inner FinalizerPlanError, so this is corroborating symptom evidence, not a newly proven root-cause trace. No duplicate or claimed new flake.

## References

- file:explicit:3bc65282f02451a54bf8daa3

## Lineage

```mermaid
flowchart TD
    n0["sase-1t4: Finalizer provenance_id exceeds core's 160-byte bound for long config-layer paths [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cdx][1] | Check high-impact bug evidence, current status, and reproduction before ranking | 2 |
| read-by | [agent:research.6j.cld][2] | Evaluating bug task beads for ranked fix list | 1 |
| read-by | [agent:research.6j.grk][3] | Need remaining candidate details after stale-CI filtering | 2 |
| read-by | [agent:sase-1t2.11.1.land][4] | Need the candidate report to judge duplicate of epic sase-1t2.11.1 follow-up | 1 |
| read-by | [agent:sase-1t2.land][5] | Check whether the known finalizer canary TMPDIR bug is still open | 1 |
| read-by | [agent:sase-1xe.4][6] | Bug fixed by phase sase-1xe.4 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t2.11.1.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t2.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.4/README.md

<!-- sase:referenced-by:end -->
