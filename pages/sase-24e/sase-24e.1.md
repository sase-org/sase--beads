# Bead: sase-24e.1 — Standing agent instructions on Bob area and project notes

[Bead Pages](../README.md) / [sase-24e](README.md) / sase-24e.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-24e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-24e.plan.md) · **Assignee:** `sase-24e.1.land`
**Created:** 2026-12-23 21:52:28 EST · **Closed:** 2026-12-24 06:59:43 EST
**Plan:** [202612/bob\_agent\_instructions.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_agent_instructions.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_agent_instructions.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_agent_instructions.md

<!-- sase:links:end -->

## Description

An agent_instructions list on any Bob area or project note reaches every agent that works on a task at or below that note, as a readable Instructions section that names each source note, with no change to beads whose notes set nothing.

## Notes

[2026-12-24T11:59:43Z · sase-24e.1.land] Verified. All seven phases are on their default branches: sase 446543770f; bob-cli 7209b3c03, 47f031278, 3ba71d0b8; bob-plugins 26653d49; sase-bob 7c9e8b5, f4851c6. I read each diff against the plan and its four decisions (agent_instructions, refuse, as_written, searchable). No phase left a NO COMMIT note, and there are no epic symbols.

Shared example (dev and sase_bob in a scratch vault, debug bob from 3ba71d0b8): bob agents requests -t, the sase bob mirror text, the bead text, the #bob prompt, the = editor row and the card chip all agree. An agent's setting.set is refused live and as a dry run, and an unreadable value names its line and reason.

Tests run here:
- sase-bob real-binary e2e: 94 passed, including test_real_sase_instructions.py. 6 gateway tests did not run because SASE_GATEWAY_BIN was not set.
- sase-bob unit: 2445 passed, 14 failed, all tracked in sase-22t, sase-22k and sase-22u. CI has the same 91 failing nodes before (a442db5) and after (f4851c6) the epic. ruff and mypy are clean.
- bob-plugins at 699a815a: 14328 unit tests passed, 0 failed, 35 skipped; validate and build:check pass.
- sase: 118 section and swarm-brief tests pass. Master Gate passed on d16a6e9e52.
- bob-cli: not rerun here. Linux CI passed on 3ba71d0b8. The macOS unit job is red from sase-24b and from a capture test that 2a46f5689 added and that passes again on a34896292.
Not checked: the chip and the list stage in real Obsidian, which apollo does not have.

Integration: I reviewed everything that landed in the four repos since the epic began. The new Keep, capture, merge and relation writers still use the shared agent guard, and Keep tasks reach agents through the same requests, so they inherit instructions. No code change was needed.

Follow-ups:
- 24e.1.1 #1: +1 on sase-21k, sase-1xh, sase-1ai and sase-20b.
- 24e.1.2 #1 (column-zero lists) and 24e.1.4 #1 (replacing a block list): declined, both fixed in 3ba71d0b8. I confirmed both with that build.
- 24e.1.3 #2 (edit a list item): filed as sase-24j.
- 24e.1.3 #3 (real Obsidian): no bead. Bryan's first edit of sase_bob.md in the = editor is that check, and the handoff says so.
- 24e.1.5 #1 (text about links stops intake): confirmed, filed as sase-24i.
- 24e.1.5 #2: +1 on sase-22t, sase-22k, sase-22u and sase-20u.

Still to update before Bryan sees this: sase and sase-bob on athena, apollo and mac (sase update), and bob on all three. The Mac's vault also needs bob-ledger-tools 1.208.0 or newer; it has 1.207.1. bob-cli-15g.1.9 is already rolling out bob. I ran no install.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-24e.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.land/README.md) | [sase-24e.1](sase-24e.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase--plans | [`sase--plans@ebdcc47`](https://github.com/sase-org/sase--plans/commit/ebdcc47474404c0f0249e35c9257421cf7f693ec) | docs(plans): mark the Bob agent instructions plan done | [sase-24e.1](sase-24e.1.md) | 2026-12-24 07:02:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24e.1.3][1] | Parent epic context | 1 |
| read-by | [agent:sase-24e.1.4][2] | Check epic notes and sibling phases | 1 |
| read-by | [agent:sase-24e.1.5][3] | Parent epic context and notes | 1 |
| read-by | [agent:sase-24e.1.6][4] | Parent epic context for settings-row phase | 1 |
| read-by | [agent:sase-24e.1.7][5] | Epic state, sibling phases and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.6/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.7/README.md

<!-- sase:referenced-by:end -->
