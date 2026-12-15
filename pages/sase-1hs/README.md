# Bead: sase-1hs — test\_post\_dispatch\_foreign\_race\_on\_external\_is\_exempt fails: unpushed-HEAD guard fires before the external-repo exemption

[Bead Pages](../README.md) / sase-1hs

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1hf.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md) · **Size:** large
**Created:** 2026-10-07 22:59:03 EDT · **Closed:** 2026-10-26 13:55:27 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1h9][1] | sase-1h9's commit-repair hardening (5230c3080e, da0aad15f2) introduced the unpushed-HEAD/no-commit_results guard this test now trips |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1h9/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/test_finalizers_discard_guard_before_head.py::test_post_dispatch_foreign_race_on_external_is_exempt`

Deterministic; fails in isolation and on a clean tree at master 3a4178b15a (2026-10-07, found during the sase-1hf landing check). The test raises `BuiltinCommitFinalizerError: sase stitch create --resume completed for research, but HEAD is ahead of its upstream with unpushed commits and no commit_results.json entry was recorded` (src/sase/finalizers/controller_cycle.py:281). The message originates in the commit dispatch/repair paths (src/sase/finalizers/commit_dispatch.py, commit_dispatch_followup.py, commit_repair_conflict.py), which recent sase-1h9 hardening changed (5230c3080e dispatch conflict repair resume, da0aad15f2 revision pin after repair-remaining). The post-dispatch foreign-race exemption for external repos now appears to hit the new unpushed-HEAD guard before the exemption applies. Root cause not yet confirmed.

## Notes

[2026-10-26T17:55:27Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. tests/test_finalizers_discard_guard_before_head.py::test_post_dispatch_foreign_race_on_external_is_exempt passes on HEAD (focused run, -p no:randomly); Master Gate fast suite green at HEAD.

## +1 Evidence

> **+1** by `sase-1h7.land` · 2026-10-08 01:18:03 EDT
> **Observed since:** 2026-10-07 22:10:59 EDT
>
> sase-1h7 landing (2026-10-08): test_post_dispatch_foreign_race_on_external_is_exempt failed in both just-check full-lane runs (masters c7190fb99a and 1964a5f01f) with BuiltinCommitFinalizerError 'HEAD is ahead of its upstream with unpushed commits'. Also proposed by sase-1h7.5 note #10 and sase-1h7.9 note #3 (identical on clean base).

> **+1** by `sase-1i4.land` · 2026-10-08 11:20:51 EDT
> **Observed since:** 2026-10-08 09:54:42 EDT
>
> Reproduced while landing sase-1i4, which does not touch finalizers. Serial pytest on 092fd1db05 and on stashed-clean a10a6c6035 both raise BuiltinCommitFinalizerError: stitch create --resume completed for research, but HEAD is ahead of its upstream with unpushed commits (message: commit dirty payload). Same node as this bead. Also failed in scoped check 3acd4d900f214c6830bc663849aed9dd.

## Lineage

```mermaid
flowchart TD
    n0["sase-1hs: test_post_dispatch_foreign_race_on_external_is_exempt fails: unpushed-HEAD guard fires before the external-repo exemption [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1i4.land][1] | Need the existing finalizer-test report before corroborating | 1 |
| read-by | [agent:sase-1i5.9.1.2.1.2--1][2] | close note must cite related bead | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1i4.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1i5.9.1.2.1.2.md

<!-- sase:referenced-by:end -->
