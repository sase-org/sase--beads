# Bead: sase-1uw — notification-gates.md is 6,158 words, over the 6,000-word reference cap, so docs-lint fails on master

[Bead Pages](../README.md) / sase-1uw

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1uu.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1uu.land/README.md) · **Size:** small
**Created:** 2026-11-21 13:19:22 EST · **Closed:** 2026-11-22 15:41:54 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1sr][1] | sase-1sr edits the same notification-gates.md page for a schema correction; coordinate the split to avoid collisions |
| related | [bead:sase-1uy][2] | Both involve docs/reference/automation/notification-gates.md; coordinate wording work with the existing word-budget split. |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1sr/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1uy/README.md

<!-- sase:links:end -->

## Description

All three sase-1uu phase beads proposed this follow-up (sase-1uu.1 note #2, sase-1uu.2 note #3, sase-1uu.3 note #1). `just docs-lint` (the `lint (docs contract)` stage of `just check` / `just lint`) fails on master 333f244b50:

\```
error: reference/automation/notification-gates.md: over budget at 6158 words (cap 6000 for reference/). This page may not grow. Split it: anything longer than one goal is two guides.
check_docs: 1 error(s)
\```

History: the page was already 6,009 words before 07411341e3 / da2165b80f (sase-1ut gate-turn epic) grew it to 6,158. Epic sase-1uu never touched it.

Fix: read the docs_writing memory note first, then split the page by goal, for example moving the accepted-but-failed execution / recovery material or another self-contained section into its own reference page with nav and links updated, or trim it so it ends under 6,000 words. Related: sase-1sr tracks a separate schema correction on the same page, so coordinate edits to avoid collisions.

Repro: `.venv/bin/python tools/check_docs` from the repo root.

---

\## CI failure

- **Node:** `just docs-lint (tools/check_docs: reference/automation/notification-gates.md)`

The word count is static. tools/check_docs reports 6,158 words against the 6,000 reference/ cap on 333f244b50, and the page is unchanged since da2165b80f.

## Notes

[2026-11-22T14:23:21Z · 1f5--1] REPAIR: split Debugging a gate out of notification-gates.md onto reference/automation/gate-debug.md in this workspace (sase_12 @ 3a9eb9d96f plus the running_field lazy-export landing). tools/docs_split with docs/_meta/splits/notification-gates.yml; pointer and moves.yml anchors preserved. Independent check_docs now exits 0 with only contribute/ warnings. sase-1sr word/agent schema row was not touched. Close this bead after that stitch lands on master.

[2026-11-22T20:41:54Z · sase-1ux.land] Fixed by epic sase-1ux phase sase-1ux.2 commit 1c4c89f6b4 ('trim notification-gates.md under the reference word cap'). Verified by the sase-1ux land agent at 1d4f456f41 plus its terminology rewording: tools/check_docs reports no notification-gates.md error, and the page counts 5,662 contract words (cap 6,000).

## +1 Evidence

> **+1** by `tailnet-1e.5.1.land` · 2026-11-21 22:02:35 EST
> **Observed since:** 2026-11-21 21:54:30 EST
>
> Proposing beads tailnet-1e.5.1.2 note #4 and tailnet-1e.5.1.3 note #2. Independently ran tools/check_docs against sase a144e9eadd: notification-gates.md is 6158 words versus cap 6000; Master Gate 44978114397 lint failed too. da2165b80f predates admission; this is the same deterministic docs-budget defect. No duplicate task.

> **+1** by `tailnet-1e.7.1.3.1.2.1.1` · 2026-11-21 23:50:29 EST
> **Observed since:** 2026-11-21 21:15:19 EST
>
> Independently reproduced on sase master after a stitch conflict repair, rebased onto 338543bd4b. tools/check_docs prints the identical error (notification-gates.md, 6158 words, cap 6000), and it is identical in a clean git-archive export of 338543bd4b, so it is not caused by the change under repair (src/ and tests/ only, no docs touched). Impact: under sase tool run check the lint (docs contract) stage stops the run on the first UNKNOWN, so SASE validation, committed plans, and the scoped tests never execute unless the caller adds -k. Triage labels it UNKNOWN with no owner.

> **+1** by `tailnet-1e.7.1.3.1.land` · 2026-11-22 05:28:59 EST
> **Observed since:** 2026-11-22 05:22:06 EST
>
> Cycle-churn landing independently reran tools/check_docs with the installed Python 3.14.7 interpreter on clean sase a56b89690c: notification-gates.md remains 6158 words against 6000, exit 1. Consolidates proposals from tailnet-1e.7.1.3.1.1 #4, tailnet-1e.7.1.3.1.2 #4, and payload descendants .1 #4/.2 #2/.3 #2/.4 #2/.5 #1/.6 #1. This static docs failure predates all cycle fixes; no new task.

> **+1** by `tailnet-1e.8.1.land` · 2026-11-22 08:00:49 EST
> **Observed since:** 2026-11-22 07:55:27 EST
>
> Consolidating tailnet-1e.8.1.1 note #3(1) and tailnet-1e.8.1.3 note #2: landing independently ran tools/check_docs on sase 5054d44c67, reproducing notification-gates.md 6158 words against the 6000 cap. The epic did not modify this page; unchanged deterministic pre-epic failure.

> **+1** by `1f5--1` · 2026-11-22 09:20:31 EST
> **Observed since:** 2026-11-22 09:15:00 EST
>
> Independently reproduced on sase 3a9eb9d96f in workspace sase_12 while landing the running_field lazy-export import-cycle fix. The tree only changes src/sase/running_field/__init__.py and two tests; git diff HEAD -- docs/reference/automation/notification-gates.md is empty. `.venv/bin/python tools/check_docs` exits 1 with `reference/automation/notification-gates.md: over budget at 6158 words (cap 6000 for reference/)`. The just check ToolRun 3eeb0585324dfdba27482f42f17480bf failed at lint (docs contract); triage labeled it UNKNOWN with extractor_generic and no owner, so remaining stages never ran. Same deterministic pre-existing docs-budget defect as this bead; no new task.
>
> **References:** file:monitor-diagnostic-manifest:da2etf32fymn

## References

- file:monitor-diagnostic-manifest:da2etf32fymn

## Lineage

```mermaid
flowchart TD
    n0["sase-1uw: notification-gates.md is 6,158 words, over the 6,000-word reference cap, so docs-lint fails on master [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.9c.cld][1] | Enumerate bead JSON fields the bob publisher would render as evidence | 2 |
| read-by | [agent:sase-1uu.land][2] | Verify related link and status after a timed-out batch | 1 |
| read-by | [agent:sase-1ux.land][3] | Check for concurrent edits to notification-gates.md before fixing epic-caused terminology regression | 1 |
| read-by | [agent:toobig-ai.test_admission.0][4] | Check whether this same-file documentation task duplicates or relates to the stale terminology test failure. | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9c.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1uu.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ux.land.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-ai.test_admission.0/README.md

<!-- sase:referenced-by:end -->
