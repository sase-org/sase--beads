# Bead: sase-11z — sase\_questions skill source case mismatch: "your turn ends as DONE" vs test expects "Your turn ends"

[Bead Pages](../README.md) / sase-11z

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0m0--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0m0.md) · **Size:** small
**Created:** 2026-09-16 15:09:18 EDT · **Closed:** 2026-10-26 13:51:12 EDT

## Description

tests/main/test_init_skills_sources.py::test_shipped_skill_source_is_discoverable_for_all_skill_providers[sase_questions-expected_phrases11] expects the exact-case phrase "Your turn ends as `DONE`" inside the sase_questions skill source body, but the shipped skill source (rendered from src/sase/xprompts/skills/) contains it lowercase: "...Otherwise, your turn ends as `DONE`; there is nothing after this for you to do." The test's collapse_whitespace comparison is case-sensitive, so this substring check fails deterministically. Fix is either capitalizing 'Your' in the skill source prose, or lowercasing the expected_phrases tuple entry in the test. Discovered on 2026-09-16 while verifying an unrelated gate-reclaim change (plans/202609/accepted_gate_reclaim.md) via 'just check'; the escalated full-suite run failed only this one node. Reproduced independently on a clean master checkout (git stash -u, rerun, git stash pop) with zero other changes applied, so this predates and is unrelated to the gate-reclaim work.

---

\## CI failure

- **Node:** `tests/main/test_init_skills_sources.py::test_shipped_skill_source_is_discoverable_for_all_skill_providers[sase_questions-expected_phrases11]`

Deterministic exact-case substring mismatch between static skill markdown prose and a static test expected_phrases tuple entry -- neither side is randomized, parallelism-dependent, or order-dependent. Reproduced twice: once inside the just check full-suite escalation, and once again in isolation on a clean git-stash-restored master HEAD 7636fe03b8 with none of the unrelated gate-reclaim diff applied.

## Notes

[2026-09-16T21:34:56Z · sase-11r.land] RESOLVED ON MASTER (noted by the sase-11r land agent, 2026-09-16): e17d4e0c0a (sase-11e.8.6.5.3, committed 2026-09-16T17:09:26Z) changed the prose to 'Otherwise: Your turn ends as `DONE`', and fb1e7f576b (sase-11r.2) reworded it to 'Otherwise, the handoff is complete. Your turn ends as `DONE`'. Both contain the expected exact-case phrase. The report's clean-master repro was at 7636fe03b8, which predates e17d4e0c0a. A full-lane just check at c05aa3a94a passed this node. The remaining work is only flake-baseline hygiene: the node's pre-fix full-run records still count in just selection-health --fail-on-new-flake, so a '# fixed-at: 2026-09-16T17:09:26Z <node id>' retirement naming this bead and e17d4e0c0a would clear it. Otherwise this task can close as done.

[2026-09-18T21:56:05Z · sase-11l.land] LANDING TRIAGE for proposing bead sase-11l.8 note #1: at fa61906da the source contains the required Your turn ends as DONE wording, and the exact shipped-skill parametrized node passed in the 77-test hold landing audit (2026-09-18). Existing note already attributes the repair to e17d4e0c0/fb1e7f576. Decline another task or a new failure +1; retained historical flake evidence is covered by the existing baseline.

[2026-10-26T17:51:12Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. e17d4e0c0a/fb1e7f576b restored 'Your turn ends as DONE'; the sase_questions parametrization of tests/main/test_init_skills_sources.py passes on HEAD (1 passed).

## Lineage

```mermaid
flowchart TD
    n0["sase-11z: sase_questions skill source case mismatch: \"your turn ends as DONE\" vs test expects \"Your turn ends\" [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1pj.1.1.4--1][1] | Inspect triage's possible owner for the stale shipped-plan-skill phrase test before recording the remaining baseline failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pj.1.1.4.md

<!-- sase:referenced-by:end -->
