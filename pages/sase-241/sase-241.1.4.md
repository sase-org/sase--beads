# Bead: sase-241.1.4 — Give workers the email without copying it into beads

[Bead Pages](../README.md) / [sase-241.1](sase-241.1.md) / sase-241.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-241.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-241.plan.md) · **Assignee:** `sase-241.1.4` · **Size:** medium
**Created:** 2026-12-23 12:56:18 EST · **Closed:** 2026-12-23 16:32:09 EST
**Plan:** [202612/gmail\_tasks\_for\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/gmail_tasks_for_agents.md)

## Description

worker: In sase-bob, add `sase bob mail`, the email rules and default brief, a usable bead title, and redacted `#bob` prompts. Dispatch still refuses.

## Notes

[2026-12-23T21:31:55Z · sase-241.1.4] PROPOSED FOLLOW-UP: sase-bob research-swarm tests still fail with sase-research-artifacts installed — sase-20u says they fail because the plugin is missing. With sase-research-artifacts 0.2.0 and source sase 0.19.0 installed, a bare `#research_swarm` block is refused as `missing_required_arg in sase block`. On clean e315fd7 that breaks about 80 unit nodes (most of the 91 in CI run 51323798017) and two real-SASE e2e cases: test_real_sase_blocks_dispatch_privacy_and_docs and test_real_privacy_sentinels_cover_return_redo_grants_and_logs. The other red nodes are tracked in sase-22t, sase-22u and sase-22k. Total coverage is 89.76%, under the 90% floor, for the same reason.

[2026-12-23T21:32:02Z · sase-241.1.4] FOR THE allow PHASE (sase-241.1.5): use BobClient.mail_read_available() as the capability probe. Dispatch and claims still refuse Gmail Tasks (scan.task_refusals, claim._read_and_check_task). When you lift that: drop the claims_email fixture in tests/test_claim.py, which skips the claim check; update test_dispatch_still_refuses_email_tasks (test_draft.py) and test_a_refused_claim_hides_the_email (test_macro_steps.py); and reword the "still refuse every email task" sentence in docs/dispatch.md#email-tasks. tests/fakes/mail.py has recorded Gmail Tasks for each link form plus leaked(), which lists any email words found in a text. tests/e2e/test_mail.py binds its bead by hand because dispatch refuses.

[2026-12-23T21:32:09Z · sase-241.1.4] sase-bob: `sase bob mail <bead>` (text and JSON) finds the task through the bead's agent note and prints each linked email, marked untrusted, inside a fence its text cannot close. An email bob cannot read is reported in place; an older bob says to update. BobClient has mail_read_available() and typed request_mail(). Gmail Tasks get the email rules and default brief at the start of every first draft, redo and claim in all three modes, a reworded lead-in on an older sase, and the title `Email task · <block ID>` when only mail links name them. `#bob` prompts show `[private link]` for every mail target, claimed, refused or plainly bound. Beyond the plan: a swarm member that does not own the bead is also told to run `sase bob mail`, since its prompt no longer names the email. Dispatch still refuses, as planned. Docs updated. Verified: ruff, format and mypy clean; the full unit suite has 71 more passing tests and exactly the 97 failures and errors of clean e315fd7; the guarded check (run aa86bc4c585ad79905eaad715ec310c1) exits 1 on that same set, all pre-existing. Against a debug bob f4227af1: new test_mail e2e 3 passed, other fake-SASE e2e 32 passed, real-SASE mirror/claim/privacy/redo/blocks 9 passed and 2 failed, the same 2 with the same errors on the clean base. Seven planted regressions each made the new tests fail.

## Dependencies

- **Depends on:** [sase-241.1.3](sase-241.1.3.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [sase-241.1.5](sase-241.1.5.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-241.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.4/README.md) | [sase-241.1.4](sase-241.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@a895922`](https://github.com/bobs-org/sase-bob/commit/a8959226a7a9dbac94a1048db30794050c295bda) | feat(mail): let a worker read its task's email without copying it | [sase-241.1.4](sase-241.1.4.md) | 2026-12-23 16:33:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-241.1.3][1] | What the next phase consumes from mine | 1 |
| read-by | [agent:sase-241.1.4][2] | Confirm the close | 4 |
| read-by | [agent:sase-241.1.5][3] | See what earlier phases landed and noted | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.5/README.md

<!-- sase:referenced-by:end -->
