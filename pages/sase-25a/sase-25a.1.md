# Bead: sase-25a.1 — Telegram on every machine, one bot each in one group

[Bead Pages](../README.md) / [sase-25a](README.md) / sase-25a.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-25a.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-25a.plan.md) · **Assignee:** `sase-25a.1.land`
**Created:** 2026-12-26 20:51:53 EST · **Closed:** 2026-12-27 20:47:03 EST
**Plan:** [202612/telegram\_every\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/telegram_every_machine.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/telegram_every_machine.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/telegram_every_machine.md

<!-- sase:links:end -->

## Description

Bryan can approve plans, read agent output, and launch agents on athena, apollo, and the Mac from one private Telegram group, where each machine speaks as its own bot and a message that starts with `@<machine>` runs on that machine.

## Notes

[2026-12-27T16:36:07Z · bob-dispatch] Bob task updated

\```text
+ Section: Goals
- Section: The Goal
\```

The Bob Task section of sase-25a is the current version.

[2026-12-28T01:47:03Z · sase-25a.1.land] Landing verification for "Telegram on every machine, one bot each in one group".

Verified:
- Read the plan, all eight phase beads and every note, and the code: sase 7b7a1b3c28; sase-telegram c177638, 6acc493, 477b0d0 and 18cc020; chezmoi 09b291ca, 71af5332 and 32565fc9. No NO COMMIT notes and no epic symbols.
- Decisions: the Mac is in the group, notifications carry no machine name in their text, "sase telegram doctor" exists, and the decision record is written.
- Live, read-only, on all three machines: "sase telegram doctor" exits 0 with the right bot in the group, and telegram_receiver runs with 0 restarts.
- sase-telegram check passed at 13f8e97 with the docs edits below: ruff, mypy, 1352 tests (run efd599ef2a2ab923c53dec454094a811). sase check passed with the edits below: every stage, 177 selected test files (run e86fbfdc9e01d5aeac50eb70066d2aa1).
- The phone checks of phase switch were done with Bryan (sase-25a.1.7 notes 5 to 14), and list, launch and approval on the Mac too (sase-25a.1.8 note 5).

Not verified live: the "Mac is asleep" notice. Bryan asked to skip it, so it is covered by tests and a replay only (sase-25a.1.8 note 6). The question about a late launch was also never seen on a phone; tests cover it.

Integration edits in this landing:
- "sase axe job doctor" no longer warns about the chat variables on a machine that telegram.group lists (sase-25a.1.7 note 3). It gave a false WARN on athena and apollo; with the edit it reports OK on apollo's live config.
- sase-telegram README, docs/inbound.md and the comment in default_config.yml say that telegram.group replaces the two env variables (sase-25a.1.7 note 4).
- New decision record decisions:one-telegram-bot-per-machine, republished.
- Later commits needed no change: sase-telegram fa410e9 (gate copy buttons) and 3d765fe (question buttons) work with the group's reply boxes, and the sase commits up to 1d09173311 do not touch this feature.

Follow-ups:
- New tasks: sase-265 (launch card without name and buttons; .1 note 6 and .8 note 4), sase-266 (code markers after an emoji; .4 note 1, reproduced), sase-267 (fixed /tmp paths in plugin tests; .5 note 1), sase-268 (photo reply launches an agent; .5 note 2), sase-269 (nothing reads SASE_TELEGRAM_BOT_USERNAME; .7 note 4).
- Corroborated: sase-21k (.2 note 1), sase-21l (.2 note 2), sase-20b (.2 note 3).
- Declined: .3 note 1, a second receiver after the chat ID changes. ensure_receiver_running() does nothing while the service config has an available telegram_receiver, and the plugin always ships that entry. No machine configures the old tg_inbound job either.
- Still for Bryan, from sase-25z (sase-25a.1.7 note 16): try a fresh Telegram question. Athena and apollo have the fix (0.4.39); the Mac still runs 0.4.38 and needs "sase update".

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-25a.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.land/README.md) | [sase-25a.1](sase-25a.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7979b4c`](https://github.com/sase-org/sase/commit/7979b4c34846ea7b2348046fd78ad7eae3bb52c5) | fix(doctor): accept telegram.group in place of the Telegram chat variables | [sase-25a.1](sase-25a.1.md) | 2026-12-27 21:07:16 EST |
| sase-telegram | [`sase-telegram@eba00cf`](https://github.com/sase-org/sase-telegram/commit/eba00cfbd458ebbfa67959ae122c14e5da27e194) | docs(telegram): say that telegram.group replaces the chat variables | [sase-25a.1](sase-25a.1.md) | 2026-12-27 21:08:06 EST |
| sase--plans | [`sase--plans@b71e48e`](https://github.com/sase-org/sase--plans/commit/b71e48e5d474f141fd7c4876b5036a92293601cd) | docs(plans): mark the Telegram on every machine plan done | [sase-25a.1](sase-25a.1.md) | 2026-12-27 21:08:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--7][1] | Check whether this epic touches the Files deck or the release window | 1 |
| read-by | [agent:sase-25a.1.4][2] | Epic notes and state | 1 |
| read-by | [agent:sase-25a.1.6][3] | Need epic notes and phase list | 1 |
| read-by | [agent:sase-25a.1.7][4] | Parent epic status and notes for phase switch | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-25a.1.7.md

<!-- sase:referenced-by:end -->
