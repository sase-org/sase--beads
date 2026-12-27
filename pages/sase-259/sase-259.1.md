# Bead: sase-259.1 — Copyable text on every SASE gate

[Bead Pages](../README.md) / [sase-259](README.md) / sase-259.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-259.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-259.plan.md) · **Assignee:** `sase-259.1.land`
**Created:** 2026-12-26 18:09:52 EST · **Closed:** 2026-12-27 04:13:21 EST
**Plan:** [202612/gate\_copy\_panel.md](https://github.com/sase-org/sase--plans/blob/main/202612/gate_copy_panel.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/gate_copy_panel.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/gate_copy_panel.md

<!-- sase:links:end -->

## Description

On any gate, Bryan can press y and copy an exact command, URL, document or note without answering the gate.

## Notes

[2026-12-27T09:13:21Z · sase-259.1.land] Landing verification for "Copyable text on every SASE gate".

Verified:
- Read all five phase beads, every note, the plan and the commits (sase 3b70fd4036, d33a777126, 002968c3c0, 43196d396a; sase-core cf51727f; sase-telegram fa410e9). No NO COMMIT notes. The three decisions are honored: digit keys, no copy shelf, limit of five found values. No feature flag, question facade names unchanged.
- Opened a real gate bundle of all 12 registered kinds through the notification dispatcher in an isolated store and pressed y. The six shared-modal kinds, sudo and question opened a panel; launch, hitl, plan and epic_plan copied directly. The gate stayed open, wrote no response and its bundle did not change. The screenshot gate with y 3 gave the exact command.
- 189 epic and question tests passed, including the fast-key tests and the all-kinds table. sase-core-revision.txt contains cf51727f. The sase-telegram check passed (run 60f6330e1e5956d838008543588b54d0).
- After the integration edits, sase tool run check passed on aaf7844031 (run f4c0e9686a2c2b935d482a50742012d4), and 16 custom-gate and sudo screenshots were unchanged.

Integration edits in this landing:
- Copy-panel rows cut a long command that starts with a path only at its end (sase-259.1.2 note 2). The sudo panel now uses the shared helper.
- agent-workflows.md describes the question copy panel correctly (sase-259.1.2 note 3), and notification-gates.md says Telegram adds buttons (sase-259.1.5 note 2).
- Other commits since the epic began, up to 5b4c0114f5 (reboot, stats, config schema, runner splits, Files deck, bead section Markdown), needed no change.

Skill: sase_gate is deployed for all seven providers from aaf7844031 (chezmoi 7dee113e). Only those files were applied, because a full chezmoi apply would have overwritten the live ~/.config/bob/config.yml, which differs from its source.

Follow-ups:
- New tasks: sase-25g (Enter on the sudo modal, from .2 note 1), sase-25h (import gate resources, .1 note 4), sase-25i (bracket kept on refs, .3 note 1), sase-25j (Telegram refresh parse mode, .5 note 1), sase-25k (split notification-gates.md, .4 note 2), sase-25l (skill init deletes plugin skills, found while landing).
- Corroborated: sase-20b (.1 note 1 and .3 note 4), sase-1vv (.3 note 2), sase-1rv (.3 note 3), sase-1ui (found while landing). Noted on sase-1zg that the deployed skills are current.
- None declined.

Not checked: live Telegram, and a live gate over SSH and tmux.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-259.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.land/README.md) | [sase-259.1](sase-259.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ec524b3`](https://github.com/sase-org/sase/commit/ec524b3c75cb2c476c2a70068b433a054b1d5579) | fix(tui): keep the program visible in copy panel previews of long commands | [sase-259.1](sase-259.1.md) | 2026-12-27 04:16:34 EST |
| sase--plans | [`sase--plans@0e0bf2a`](https://github.com/sase-org/sase--plans/commit/0e0bf2a7f54d21186cf86ac3f9e141bd0c3dab66) | docs(plans): mark the gate copy panel plan done | [sase-259.1](sase-259.1.md) | 2026-12-27 04:17:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--7][1] | Check whether this epic touches the Files deck or the release window | 1 |
| read-by | [agent:sase-259.1.1][2] | Epic context | 1 |
| read-by | [agent:sase-259.1.3][3] | See sibling phases and notes | 1 |
| read-by | [agent:sase-259.1.4][4] | Need parent epic context and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.4/README.md

<!-- sase:referenced-by:end -->
