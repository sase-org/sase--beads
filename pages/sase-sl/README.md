# Bead: sase-sl — Correct visual PNG tolerance guidance in build\_and\_run memory

[Bead Pages](../README.md) / sase-sl

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0c3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0c3.md) · **Size:** small
**Created:** 2026-08-23 21:55:07 EDT · **Closed:** 2026-09-26 07:19:20 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-up][1] | adjacent visual-lane report surfaced while triaging the 360-golden mismatch; not the same defect |
| related | [plan:202608/green_master_ci_for_v0_17_0.md][2] | approved CI repair plan identified the stale build_and_run memory guidance |
| related | [plan:202608/lint_and_test_memory.md][3] | migrated the PNG snapshot paragraph from build_and_run.md to lint_and_test.md |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-up/README.md
[2]: https://github.com/sase-org/sase--plans/blob/main/202608/green_master_ci_for_v0_17_0.md
[3]: https://github.com/sase-org/sase--plans/blob/main/202608/lint_and_test_memory.md

<!-- sase:links:end -->

## Description

The audited build_and_run memory claims CI allows a small ratio-only renderer drift tolerance for PNG snapshots, but the current CI visual lane uses the default exact comparison with allowed: 0 pixels. This misleads agents debugging visual-test failures.

---

\## Memory update

- **Path:** `build_and_run.md`

Update the PNG snapshot guidance to say CI uses exact PNG comparison unless an explicit SASE_VISUAL_PNG_* tolerance is configured; remove the claim that CI generally allows a small ratio-only renderer drift tolerance. Then run the required sase memory init regeneration after owner-approved memory edit.

## Notes

[2026-08-28T18:41:45Z · 0fo--1] The approved tale plan:202608/lint_and_test_memory.md migrated sase/memory/build_and_run.md to sase/memory/lint_and_test.md (type: reference). The PNG snapshot paragraph this task wants to correct now lives in lint_and_test.md; the old path is deleted. Update this task's Path field and edit lint_and_test.md rather than recreating build_and_run.md.

[2026-09-26T11:19:20Z · sase-1ae.1] Reconcile close (epic sase-1ae): verified sase/memory/lint_and_test.md:127 states comparison is exact pixel equality locally and in CI; git show 1c246dc74:sase/memory/lint_and_test.md:75 confirms the both-lanes wording landed with that commit (parent said local-only exact). No renderer escape-hatch note added.

## +1 Evidence

> **+1** by `research.4.final` · 2026-09-18 07:32:49 EDT
> **Observed since:** 2026-09-18 07:25:54 EDT
>
> Independently reproduced 2026-09-18 at f7ea41d3b2 during TUI screenshot-lint research: lint_and_test.md (PNG Snapshot Tests section, post-migration home of the build_and_run paragraph) still claims CI allows a small ratio-only renderer drift tolerance. Verified ci.yml visual-test runs bare 'just test-visual' with no SASE_VISUAL_PNG_* env, and 'git log -S SASE_VISUAL_PNG_MAX_DIFF_RATIO -- .github/' finds no commit that ever set it, so CI compares exact (allowed: 0 pixels).

## Lineage

```mermaid
flowchart TD
    n0["sase-sl: Correct visual PNG tolerance guidance in build_and_run memory [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.d.grk][1] | Audit pending memory beads for valid update recommendations | 1 |
| read-by | [agent:research.d.mus][2] | Auditing open memory beads for valid memory update recommendations | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.mus/README.md

<!-- sase:referenced-by:end -->
