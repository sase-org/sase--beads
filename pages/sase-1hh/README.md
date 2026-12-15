# Bead: sase-1hh — macros.md %auto row is stale: bare %auto archives tale plans, auto-answers questions, and launches epics

[Bead Pages](../README.md) / sase-1hh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.41.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.41.final/README.md) · **Size:** small
**Created:** 2026-10-07 15:22:05 EDT · **Closed:** 2026-10-09 02:23:34 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/auto_p0_safety_tales.md][1] | The docs_truth phase rewrites the %auto docs and the macros.md memory row |
| related | [bead:sase-1hg][2] | Same %auto contract drift; fixing D1 parsing and the D3/D4 doc truth should land consistently |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/auto_p0_safety_tales.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hg/README.md

<!-- sase:links:end -->

## Description

The core `macros.md` directive table row for `%auto` reads: "`%auto[:plan/tale/epic]`
| `%a` | Auto-approve next plan; `tale`/`epic` commit SDD then launch follow-up". That is
stale in two ways, verified on master 142636c528:

1. Bare `%auto` also archives tale plans. Since 005f431eb8 (2026-07-18), the tale gate's
   primary branch has been `[approve, commit]` with every option default_selected, and
   `resolve_auto_selection` returns that branch. All 557 auto-resolved tale plan bundles
   under ~/.sase/interaction_requests/plan with a recorded selection chose
   `approve`+`commit`. The June fix a3e494d938 ("keep auto plan approvals
   non-committing") no longer describes current behavior.
2. `%auto` is not plan-only. It auto-resolves question gates (first option), and
   `is_auto_approve_active()` treats any stored argument, including `:tale`/`:epic`, as
   active. It also auto-approves and launches epic plans.

Every agent loads this row as core memory, so it misleads them about what `%auto` grants.
docs/macros.md (Auto Directive section and the `%auto:epic` paragraph at ~3204) has the
same drift and should be corrected in the same change.

Evidence and context: research:202610/auto_directive_autonomy_policy/auto_directive_autonomy_policy__final.md
(defects D3/D4).

---

\## Memory update

- **Path:** `macros.md`

Rewrite the %auto table row to describe gate auto-resolution: bare %auto approves and archives tale plans (same as Enter), approves and launches epic plans, and answers questions with the first option; :tale/:epic restrict which plan tier may auto-resolve and still auto-answer questions; launch/sudo/custom gates are never auto-resolved.

## Notes

[2026-10-09T06:23:34Z · sase-1id.6] docs_truth: memory macros.md %auto row rewritten to closed vocabulary (verified via sase memory read); docs/macros.md Auto Directive section + table/completion/cheat-sheet/plan-approval passages rewritten, stale opaque-argument and %auto:epic-skips-questions claims removed; sase_questions skill gained Recommended-Option-First section with tests/main/test_init_skills_sources.py phrase, 19 passed

## References

- file:explicit:af989148b8fed332b0e253ae

## Lineage

```mermaid
flowchart TD
    n0["sase-1hh: macros.md %auto row is stale: bare %auto archives tale plans, auto-answers questions, and launches epics [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1l5][1] | Status of %auto improvement work for research report | 1 |
| read-by | [agent:research.0l.cld][2] | Check status of %auto P0 defect beads before UX design | 1 |
| read-by | [agent:research.0m.cld][3] | Check status of the %auto P0 defect beads filed by the autonomy policy research before recommending epics | 1 |
| read-by | [agent:research.0m.final][4] | Check status/scope of %auto-related task beads to decide which belong in pre-epic tales vs epics | 1 |
| read-by | [agent:research.0m.grk][5] | Need D3/D4 memory bead status for epic-split research | 1 |
| read-by | [agent:sase-1id.6--1][6] | phase docs_truth needs to close this task bead | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1l5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0l.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0m.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0m.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0m.grk/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1id.6.md

<!-- sase:referenced-by:end -->
