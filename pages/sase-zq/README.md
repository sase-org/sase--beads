# Bead: sase-zq — Require explicit bead decisions when creating stitches

[Bead Pages](../README.md) / sase-zq

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0jp](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0jp.md) · **Assignee:** `sase-zq.land`
**Created:** 2026-09-11 15:33:35 EDT
**Plan:** [202609/explicit\_bead\_action.md](https://github.com/sase-org/sase--plans/blob/main/202609/explicit_bead_action.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/explicit_bead_action.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/explicit_bead_action.md

<!-- sase:links:end -->

## Description

Prevent commits from closing unfinished beads by requiring an explicit close or keep decision for bead-associated stitch creation, including host finalization and checkpoint recovery.

## Notes

[2026-09-12T11:04:41Z · sase-zm.1] DISCOVERED ISSUE: just check was red at lint (symvision) on clean trees because sase-zq.1 exported FinalizerAssignedBeadWire and finalizer_assigned_bead_from_dict for sase-zq.2 but closed without --epic-symbol. Reproduced 2026-09-12 on sase-zm.1 at master 9c2eb4a35: unused public symbols in src/sase/core/finalizer_wire.py. Re-keyed Justfile _lint-symvision to --epic-symbol sase-zq.2(...) so the still-open integrate_policy phase owns them. Drop those two entries when zq.2 (or a later zq phase) actually consumes them from another src file, or if they become private.

[2026-09-16T21:41:48Z · sase-11r.land] DISCOVERED ISSUE (sase-11r land agent, 2026-09-16): 'sase final submit' refuses every repository decision with bead_action "close" unless the agent hand-writes a bead_status fact, even though the bead is readable. _validate_commit_decision (src/sase/finalizers/declaration_manifest.py) passes the manifest decision straight into validate_finalizer_bead_decision. Its bead_action_request_for_decision (sase-core bead_action/policy.rs) copies decision.bead_status, which is None because the /sase_final manifest_template has no bead_status field and submit never calls bead_status_fact(). decide_bead_action then maps None to unreadable_bead_status ('the assigned bead status could not be read; close is refused'). Evidence: final_submission_attempts.jsonl across ~/.sase/projects/gh_sase-org__sase/artifacts/ace-run/202609 records 135 such refusals from 2026-09-12T16:08:33Z (just after df33453b7f 'require explicit bead action') through 2026-09-16T21:39:53Z. Of 958 accepted September repository decisions, only 1 used close (20260912161215, which supplied bead_status: closed by hand). Everyone else falls back to keep; for example, sase-11r.2 was refused at 18:09:21Z and resubmitted keep at 18:09:45Z, and this land run was refused for a bead that 'sase bead show --format json' reports as closed. Impact: the documented '/sase_final close' path is dead, so agents must close beads by hand and the host close never runs. Suggested fix: have submit read the live status (bead_status_fact for the primary repo) before validating, or defer the status check to the post-commit close where commit_dispatch_followup already reads it.

[2026-09-24T00:42:56Z · 0qe] DISCOVERED ISSUE (update, 2026-09-23): the submit-time close refusal in note #2 is still live on master 09dda64b5. ace-run final_submission_attempts.jsonl now records 370 unreadable_bead_status refusals (2026-09-12T16:08:33Z..2026-09-24T00:35:39Z), 235 of them after note #2. Latest: sase-17d.1 (run 20260923191831, refused 23:35:28Z, bead already closed by hand, so a host status read would have allowed close_idempotent) and sase-17d.2--code (run 20260923193002, refused 2026-09-24T00:07:56Z). Both resubmitted keep. The only accepted close declarations (5 in September) all hand-wrote bead_status: closed. Code path unchanged: declaration_manifest._validate_commit_decision -> validate_finalizer_bead_decision -> policy.rs decide_close maps bead_status None to unreadable_bead_status.

[2026-09-24T01:05:37Z · 0qe.f0] Fixed submit-time unreadable_bead_status (notes #2/#3) by having the host read the live bead status in declaration_manifest (_assigned_bead_status/_host_close_bead_status via bead_status_fact) and threading host_records through validate_provider_payloads in declaration.py and commit_declaration.py. New tests: tests/test_finalizer_declaration_bead_close_status.py (11 cases: in_progress/closed accept, other/unreadable/raises refuse, host-fact-wins, keep/no-bead/non-primary/missing-record, reload) plus live close e2e in tests/test_finalizers_live_e2e.py.

[2026-09-24T01:15:51Z · 0qe.f0--1] Submit-time unreadable_bead_status defect from notes #2/#3 is fixed: declaration_manifest now drops any agent-authored bead_status and sets the host-read live status (via bead_status_fact at the primary repo's host-recorded path) for primary-repository close decisions across all three validation paths (submit, currency check, accepted-declaration load). New tests: tests/test_finalizer_declaration_bead_close_status.py (10 cases) plus a live close e2e in tests/test_finalizers_live_e2e.py. Targeted suites green (106 passed). just check still red on a pre-existing symvision private-import failure present on the clean tree (usage/_refresh_*, _presentation_* etc. from the recent split); unrelated to this change. Status untouched; land assignee owns it.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-zq.1](sase-zq.1.md) | Shared bead decision contract | ✓ closed | medium | 2026-09-11 | 0 | 2 |
| [sase-zq.2](sase-zq.2.md) | Enforce and carry the decision through every commit path | ✓ closed | medium | 2026-09-11 | 1 | 1 |
| [sase-zq.3](sase-zq.3.md) | Verify lifecycle and recovery across the integrated system | ✓ closed | medium | 2026-09-11 | 0 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-zq: Require explicit bead decisions when creating stitches [in_progress]"]
    n1["sase-zq.1: Shared bead decision contract [closed]"]
    n2["sase-zq.2: Enforce and carry the decision through every commit path [closed]"]
    n3["sase-zq.3: Verify lifecycle and recovery across the integrated system [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-zq.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zq.2/README.md) | [sase-zq.2](sase-zq.2.md) | 1 |
| [bbugyi200.athena.sase-zq.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-zq.land.md) | [sase-zq](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@3102a21`](https://github.com/sase-org/sase-core/commit/3102a210930db10c5ff44a584526090599b77c29) | feat: Shared bead decision contract (sase-zq.1) | [sase-zq.1](sase-zq.1.md) | 2026-09-12 05:19:34 EDT |
| sase | [`ed11c13`](https://github.com/sase-org/sase/commit/ed11c135483179910fcf5f2c89a3431facfd570d) | feat: Shared bead decision contract (sase-zq.1) | [sase-zq.1](sase-zq.1.md) | 2026-09-12 05:19:53 EDT |
| sase | [`df33453`](https://github.com/sase-org/sase/commit/df33453b7f9b0012f549b64174d9364e05889da5) | feat(commit): require explicit bead action | [sase-zq.2](sase-zq.2.md) | 2026-09-12 10:45:26 EDT |
| sase | [`89540f5`](https://github.com/sase-org/sase/commit/89540f59231f411646f02174f03c9f5cdf2da0be) | feat: Verify lifecycle and recovery across the integrated system (sase-zq.3) | [sase-zq.3](sase-zq.3.md) | 2026-09-12 12:22:53 EDT |
| sase | [`92f99bc`](https://github.com/sase-org/sase/commit/92f99bc14ce9b8e72f83c98c9f7c6f396439ad79) | fix(final): finish explicit bead action integration | [sase-zq](README.md) | 2026-09-12 15:09:26 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0qe.f0--1][1] | need epic context to add completion note for submit-time bead close fix | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0qe.f0.md

<!-- sase:referenced-by:end -->
