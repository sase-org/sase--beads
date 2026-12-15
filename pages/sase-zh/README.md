# Bead: sase-zh — just check \_lint-test-waits fails on provider\_drain\_e2e sleeps missing pragmas

[Bead Pages](../README.md) / sase-zh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-54.test\_core\_agent\_launch\_wire.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-54.test_core_agent_launch_wire.0/README.md) · **Size:** small
**Created:** 2026-09-10 20:40:28 EDT · **Closed:** 2026-10-26 13:50:06 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-18r][1] | Same _lint-test-waits gate and failure class (fixed-sleep-missing-pragma) in a different test file |
| related | [bead:sase-zi][2] | Both were introduced by 63a5dbef1; restart mutation audit and provider-drain wait pragmas need distinct fixture repairs. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18r/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-zi/README.md

<!-- sase:links:end -->

## Description

The required just check run fails deterministically in tools/check_test_wait_helpers. It reports fixed-sleep-missing-pragma at tests/fakey/test_provider_drain_e2e.py:65 and :86. This turn's diff only split agent-launch wire tests and updated related metadata, with no edits to tests/fakey/test_provider_drain_e2e.py. Fix by replacing the fixed sleeps with observable waits or adding inline '# sase-test-wait: <reason>' pragmas that explain why each positive literal sleep is required.

---

\## CI failure

- **Node:** `tests/fakey/test_provider_drain_e2e.py:65,86`

Deterministic static lint over source text: reproduced on repeated just check runs on the same tree, fails before pytest runtime, and names fixed missing-pragma source locations rather than a timing-sensitive assertion.

## Notes

[2026-09-11T02:49:18Z · sase-zf.land] Observed while landing epic sase-zf (proposed on sase-zf.3 note #2): this is fixed on master. Commit 1546398fa (sase-xe.16.11.7.14.6.1) added '# sase-test-wait:' pragmas to tests/fakey/test_provider_drain_e2e.py lines 65 and 86, and 'just _lint-test-waits' now passes on master 26d84256a. Candidate for close at triage.

[2026-09-12T10:19:33Z · sase-z4.6.5.4.land] PROPOSAL DISPOSITION from sase-z4.6.5.4 landing: .2 note #1 and .3 note #2 duplicate this wait-pragma defect. At 96c3877e0 both required pragmas remain on provider_drain_e2e.py lines 65 and 86; ./.venv/bin/python tools/check_test_wait_helpers exited 0 on 2026-09-12. This independently confirms your note #1 fix; no failure corroboration or new task.

[2026-10-26T17:50:06Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 1546398fa added '# sase-test-wait:' pragmas; tools/check_test_wait_helpers exits 0 on HEAD and lint is green in Master Gate at HEAD.

## +1 Evidence

> **+1** by `sase-yy.8.land--1` · 2026-09-10 20:50:47 EDT
> **Observed since:** 2026-09-10 20:45:36 EDT
>
> Independent landing reproduction at 8eabf9ecf: tools/check_test_wait_helpers exits 1 at tests/fakey/test_provider_drain_e2e.py:65,86, fixed-sleep-missing-pragma. Same proposals as sase-yy.8.5 note #1 and sase-yy.8.4 note #2. Source-only lint is deterministic; this audit changed no provider-drain code.

## Lineage

```mermaid
flowchart TD
    n0["sase-zh: just check _lint-test-waits fails on provider_drain_e2e sleeps missing pragmas [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:toobig-9m.agent_artifact_run_trash.0][1] | Need to judge whether the hijack e2e test-waits failure is a semantic duplicate | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-9m.agent_artifact_run_trash.0/README.md

<!-- sase:referenced-by:end -->
