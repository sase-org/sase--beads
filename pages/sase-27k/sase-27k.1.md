# Bead: sase-27k.1 — Audited, visible reads of other projects' memory

[Bead Pages](../README.md) / [sase-27k](README.md) / sase-27k.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27k.plan.md) · **Assignee:** `sase-27k.1.land`
**Created:** 2026-12-29 13:13:44 EST · **Closed:** 2026-12-30 08:52:09 EST
**Plan:** [202612/cross\_project\_memory\_reads.md](https://github.com/sase-org/sase--plans/blob/main/202612/cross_project_memory_reads.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/cross_project_memory_reads.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/cross_project_memory_reads.md

<!-- sase:links:end -->

## Description

An agent can read all of another project's memory, core notes included, with the `sase memory read -p` command it already knows. Each read is recorded once, under the agent that made it, and every SASE screen that shows memory reads says whose memory it was.

## Notes

[2026-12-30T09:24:21Z · sase-27r--code] DISCOVERED ISSUE: tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget exceeds the 11,366,949-byte cap after phase sase-27k.1.7. tools/tui_import_closure --diff measured 11,353,922 bytes at fc8b4aaf62, then 11,374,294 at 9c11c0fed0 (+20,372). Newly eager sase.memory.agents_view and agents_view_render account for 11,761 and 5,474 bytes. Consider deferring those imports until use. On 49e619cbe669 the check (run 9744f857cebae39c9825f94fd6775e38) measured 11,377,553 bytes with zero change from the Telegram work. CPU time was under budget.

[2026-12-30T10:51:07Z · sase-27k.1.land] LANDING CHECK on f943d8a048 (core pin 5307ec6b). All 8 phases are real and in place, the reviewer decisions are honored, and later master commits need no integration. 1,056 targeted tests, 6 PNG snapshots and the startup import budget pass.

REMAINING WORK, planned as a tale that also closes this epic:
1. MEMORY, GLOSSARY and SKILLS hang on "resolving..." for any agent that read bob-cli memory. Cause: the read_blobs deadlock in sase-core (sase-1mb), older than this epic but reached through its main use case.
2. The AGENTS.md view prints commands from bob-cli's authored web text without -p, so they read the wrong project.

FOLLOW-UP TRIAGE (complete):
- 1.1 #2 per-path summary: declined, done in 1.4.
- 1.2 #1 and 1.8 #1 symvision and sase-bob: +1 on sase-20b.
- 1.2 #2 temp-leak guard: +1 on sase-28p.
- 1.4 #3 and 1.5 #2 adopt-project completion: declined, fixed by 8f3c9dd594; tests/completion passes.
- 1.4 #4 test_a_crash_is_undone_with_one_key: declined, the whole file passed 14 of 14 runs after 0b69c87006.
- 1.5 #1 stale dev-3m.1.7 whitelist: declined, already fixed upstream.
- 1.6 #1 memory init --check on untracked files: new task sase-28w.
- 1.6 #2, 1.7 #1 and 1.8 #2 GIT_EDITOR=false: +1 on sase-200.
- Epic note 1, startup budget: fixed in 1.8. Now 11,363,084 bytes against a cap of 11,366,949.
- Found while landing: sase-28t (memory log hides the path at 80 columns, older than the epic).
- Required by the plan: sase-28u (stray log folders) and sase-28v (measure adoption, snoozed to 2027-01-20).
- Skill deploy: not done. The installed sase 480a411ccf refuses the command the new skills teach. +1 on sase-1zg says when and how to deploy.

[2026-12-30T13:52:09Z · sase-27k.1.land--code] All eight phases verified on f943d8a048 by the land agent (note 2), then the two gaps it found were fixed in plan:202612/finish_cross_project_memory_reads.md.
1. The MEMORY lane no longer hangs. The read_blobs deadlock (sase-1mb) is fixed in sase-core. bob-cli timelines return in 2.54 s (docs.md, uncached), 0.12 s (decisions.md) and 0.13 s (AGENTS.md). In the workspace TUI, sase-27k.1.land showed '+bob-cli AGENTS.md' under MEMORY, 'memory read 05:29' under WORKSPACES, SKILLS resolved, and no git process was left blocked.
2. Authored memory commands in another project's AGENTS.md view now carry -p (or the cd form). All 7 commands in the real bob-cli view name bob-cli.
Checks: sase-core check b68da330d15c08006fab559f1e87b7a1 passed. The sase check 8c802bfec3867b2fc1c281821b513cb9 passed every lint and docs stage and 74,203 tests; 2 tests failed. Both are known flakes that passed 3 of 3 alone on the same tree, recorded as +1 on sase-1ry and sase-270. The check was not rerun to green.
Skills: sase_memory_read and sase_repo deployed for all 7 providers from the installed sase 0.20.0+112.g9e4cc6194 (chezmoi 5b32f1e0). Nothing was deleted.
Follow-up triage is in note 2.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-27k.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27k.1.land.md) | [sase-27k.1](sase-27k.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@1dc9c9d`](https://github.com/sase-org/sase-core/commit/1dc9c9d8a7dc1214b8345f0926f82ca9b21c43f5) | fix(history): stop batched git readers from deadlocking on long histories | [sase-27k.1](sase-27k.1.md) | 2026-12-30 08:54:40 EST |
| sase | [`8483548`](https://github.com/sase-org/sase/commit/84835488191721185663329f0ae8b28760d732f6) | fix(memory): qualify authored commands in another project's AGENTS.md view | [sase-27k.1](sase-27k.1.md) | 2026-12-30 08:56:09 EST |
| sase--plans | [`sase--plans@5bc24a7`](https://github.com/sase-org/sase--plans/commit/5bc24a78e70abb4c2acb07cecf3ed68134823fc8) | docs(plans): mark the cross-project memory reads epic done | [sase-27k.1](sase-27k.1.md) | 2026-12-30 08:57:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-27k.1.7][1] | Need parent epic overview and sibling phases | 1 |
| read-by | [agent:sase-27k.1.8][2] | Need parent epic context and sibling phase status | 2 |
| read-by | [agent:sase-27r--code][3] | Check for an existing report before attaching startup footprint evidence to the live memory reads epic | 2 |
| read-by | [agent:sase-27s--code][4] | Find my redundant note's number | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.7/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.8/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27r.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27s.md

<!-- sase:referenced-by:end -->
