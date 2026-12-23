# Bead: sase-241.1 — Let agents work Bob's Gmail Tasks

[Bead Pages](../README.md) / [sase-241](README.md) / sase-241.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-241.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-241.plan.md) · **Assignee:** `sase-241.1.land`
**Created:** 2026-12-23 12:56:16 EST · **Closed:** 2026-12-23 18:48:16 EST
**Plan:** [202612/gmail\_tasks\_for\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/gmail_tasks_for_agents.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/gmail_tasks_for_agents.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/gmail_tasks_for_agents.md

<!-- sase:links:end -->

## Description

Bryan can tag a Gmail Task for an agent in a private project, the agent can read the email and return prepared work, and accepting that work leaves the email task open.

## Notes

[2026-12-23T23:48:16Z · sase-241.1.land] Verified. All six phases are on their default branches: sase ef744258fc; bob-cli b584263c and f4227af1; sase-bob a895922 and 654edd4; bob-plugins 2c921f90. I read each diff against the plan and its three decisions (leave_open, response, gmail). No phase left a NO COMMIT note, and there are no epic symbols.

Tests against the landed code:
- Full loop: sase-bob tests/e2e/test_mail.py passes with a debug bob built from bob-cli 07f81305 (tag, draft, claim, sase bob mail, return, Accept, re-tag). The other sase-bob e2e files pass too, real SASE included, except one gateway test described below.
- sase-bob unit suite: 14 local failures, all tracked before (sase-22t, sase-22u, sase-22k). CI run 51455917713 is red, with exactly the same 89 failing nodes as before the epic. ruff and mypy are clean.
- bob-cli: Linux CI passes on 07f81305 and e5b7ee52. Its macOS job was already red before the epic.
- sase: Master Gate passed on ef744258fc, and the Claude provider tests pass here.
- bob-plugins: 14222 unit tests and 65 perf tests pass, with validate and docs:check.

Integration: the epic made bob ignore #agent inside a link label, but two bob-plugins readers still showed such a task as armed (sase-241.1.3 note 1). I fixed both to match bob, with bob's own test cases, and deployed bob-sase 0.3.1, bob-ledger-tools 1.204.1 and bob-navigation-hotkeys 2.127.1 to the athena vault. This commits with this turn. Nothing else that landed since the epic began needed a change.

Follow-ups:
- 241.1.1 #1 (symvision without sase-bob open): duplicate, +1 on sase-20b.
- 241.1.3 #1 (link-label readers): fixed here, see above.
- 241.1.4 #1 (research tests): +1 on sase-20u. They pass with sase-research-artifacts 0.3.1; CI installs none.
- 241.1.5 #1 (day-old visibility answers): filed as sase-24a.
- 241.1.5 #2: confirmed, covered by the sase-20u entry.
- 241.1.6 #1 (6 failing cycler tests): declined, already fixed by bob-plugins bc37a7d0.
- Found while landing: a gateway e2e test fails since bob-plugins 194bc0bb and passes just before it. Noted on its epic, dev-1t.1. The bob-cli macOS failure is filed as sase-24b.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-241.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.land/README.md) | [sase-241.1](sase-241.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase--plans | [`sase--plans@59d754c`](https://github.com/sase-org/sase--plans/commit/59d754ccbdb1f98d468283a007f7cd19dc8f5b5e) | docs(plans): mark the Gmail Tasks for agents plan done | [sase-241.1](sase-241.1.md) | 2026-12-23 18:50:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-241.1.5][1] | Epic context | 1 |
| read-by | [agent:sase-241.1.6][2] | See epic notes and phase statuses | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.6/README.md

<!-- sase:referenced-by:end -->
