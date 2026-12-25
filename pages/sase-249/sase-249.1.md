# Bead: sase-249.1 — Canceling a bead stops its agents

[Bead Pages](../README.md) / [sase-249](README.md) / sase-249.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-249.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-249.plan.md) · **Assignee:** `sase-249.1.land`
**Created:** 2026-12-23 19:13:59 EST · **Closed:** 2026-12-25 08:31:48 EST
**Plan:** [202612/canceled\_bead\_stops\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/canceled_bead_stops_agents.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/canceled_bead_stops_agents.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/canceled_bead_stops_agents.md

<!-- sase:links:end -->

## Description

When a person cancels a bead, in SASE or by canceling its Obsidian task, every agent launched for that bead stops with its unfinished work saved, nothing new starts for it, and both SASE and Obsidian show what happened.

## Notes

[2026-12-24T22:35:03Z · tailnet-3n.1.land--code] DISCOVERED ISSUE: test_what_survived_a_kill_is_named (added in 6dc3dd8bca, now tests/test_bead_stop_runner_trees.py:126) fails with AttributeError on any Python built without signal.pidfd_send_signal, such as apollo's uv-managed CPython 3.14.4. It reads signal.pidfd_send_signal directly, while _user_kill_tree.py:400 uses getattr with a fallback. Reproduced twice at 7ea9854cdf on 2026-12-24, once on an unmodified tree. Impact: a red full test lane there. Skip the test, or cover the fallback path, when the function is missing. Found while finishing tailnet-3n.1.

[2026-12-25T12:45:35Z · sase-249.1.land] LANDING, by sase-249.1.land on 7ee70b9fa2. All six phases and the child epic sase-249.1.3.1 are done and match the plan and the reviewer's decisions. Three small gaps that this epic caused are left. A tale fixes them and then closes this epic.

**Checked**
- Every note, the epic's commits in sase, sase-core, sase-bob and bob-plugins, and the code. No NO COMMIT notes, no --epic-symbol entries. sase-core-revision.txt contains the sase-core commit.
- Tests: 640 of this epic in sase, plus its 5 end-to-end tests with real processes; 78 cancel tests in sase-bob; 78 in bob-plugins. All passed. The Master Gate on 89d09add89, which has every commit of the epic, passed completely.
- The 45 other commits since the epic began need nothing from it. The Master Gate is red since 8861fd5378, a test split that sase-23j is repairing.
- bead_cancel_checks runs on athena without errors. No person has canceled a bead there since the update, so no real agent has been stopped yet.

**Left for the tale**
- sase-249.1.1 note 2: a swarm member that a person edits and relaunches in the TUI loses its launch bead, so a cancel misses it. A TUI retry has the same gap.
- Note 1 here: test_what_survived_a_kill_is_named fails on a Python without signal.pidfd_send_signal. Reproduced on athena by removing the function.
- sase-249.1.6 note 1: bob-cli docs/agents.md still says that a canceled line shows no chip.

**Follow-ups**
- sase-249.1.2 note 3, slow lookup of an unknown bead: declined. It takes 0.6 to 1.4 s on the sase store now, only for a bead that was removed, and the full read is what makes that answer reliable. The repeating job already skips such beads.
- sase-249.1.4 note 1, a failed bead action in the TUI says nothing: new task sase-24t. Older than this epic.
- sase-249.1.6 note 2, three cancel routes in Obsidian that do not name the agent: new task sase-24u.
- sase-249.1.5 note 1, test_macro_workflow reads the host config: same as sase-22u, which had no known cause. Added a +1 with the cause.
- sase-249.1.5 note 2: added a +1 to sase-22t, sase-22k and sase-20u.
- sase-249.1.2 note 4 and sase-249.1.4 note 2, disk footprint tests: added a +1 to sase-22r. The timing test in test_admission_processes.py is sase-1vw already; nothing to add.
- The follow-ups of sase-249.1.3.1 were settled by its own land agent (its note 1).

[2026-12-25T13:31:48Z · sase-249.1.land--code] Tale fixed the three gaps the land agent left on 7ee70b9fa2. A TUI kill-and-edit or retry relaunch now keeps the launch bead of the agent it replaces (src/sase/agent/relaunch_bead.py, wired in _launch.py, retry base split in names/_retry.py, docs sentence in bead-lifecycles.md). test_what_survived_a_kill_is_named is now pidfd-only (skipped without pidfd) plus a new via_kill test that runs everywhere. bob-cli docs/agents.md now says done shows no chip and canceled shows stopping while its dispatch run is unfinished, linking to reference/plugins/agent-stops.md; docs-check lint, drift, strict build, URLs, and lychee passed. Verified: 9 new relaunch tests, 10 runner-tree tests (pidfd skipped under the no-pidfd plugin), 303 bead-stop plus 94 cancel plus 51 runner tests, 61 restart/hijack tests, 43 force-reuse/launch-bead tests, and 11 TUI import-budget tests all passed; just fix clean. Land-agent results on 7ee70b9fa2 stand: all six phases and child epic match the plan and reviewer decisions with no NO COMMIT note; 640 sase tests, 78 sase-bob cancel tests, and 78 bob-plugins tests passed with Master Gate 89d09add89 green; the 45 other commits need nothing; bead_cancel_checks runs clean with no real cancel yet.

[2026-12-25T13:32:08Z · bryanbugyi34@gmail.com] NO COMMIT (unexplained): ended at agent killed (agent sase-249.1.land--code)

[2026-12-25T14:30:53Z · sase-249.1.land--code] Corrects notes 3 and 4. The run that wrote note 3 was killed before it could commit, so nothing it describes landed. The same tale was run again and did the work anew; its rescued draft was only a reference. This epic and sase-249 were closed and the return was recorded by the killed run, and both still hold.

**What this tale fixed**
- A person's kill-and-edit or retry-and-edit in the TUI keeps the launch bead of the agent it replaces: src/sase/agent/relaunch_bead.py, called from _launch.py before the old names are wiped. One sentence in bead-lifecycles.md.
- test_what_survived_a_kill_is_named now runs with a refused pidfd signal and with a refused kill. The pidfd case is skipped on a Python without it.
- bob-cli docs/agents.md: a done line shows no chip, a canceled one shows "stopping" while its dispatch run is unfinished.

**Three defects of the lost draft that this version does not have**
- It lost the bead of a session member. The relaunch of this tale's own agent showed that: its metadata has the clan sase-249.1 but no launch bead. A session member names no clan in its prompt but always joins its session's, so it counts as staying in its clan.
- It did not recognize retry names after .r9, which are .r-a to .r-z.
- With a hard-disabled provider the TUI sends launch units, and the draft could have made that launch fail.

**Verified**
- 20 new relaunch tests through the real sase run handler, agent lookup and core rule. Bead-stop 303, bead-stop runner with relaunch and launch-bead 92, bead-cancel 94, restart and hijack 514, force-reuse and launch 71, TUI import budget 11: all pass. Without signal.pidfd_send_signal the old test file has one failure; the new one has none and one skip.
- sase tool run check a09585941832: every lint stage passes, 70701 tests pass. The only 3 failures are the missing _continuation import from 8861fd5378, which b3c5a94027 has since repaired on master.
- bob-cli docs-check passes. just symvision passes, no --epic-symbol entries.

**Not covered:** a relaunch prompt with %if or %proc, or a retry that a person turns into a fan-out, still starts without the launch bead. No swarm prompt uses these.

The land agent's results in note 2 stand.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-249.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-249.1.land.md) | [sase-249.1](sase-249.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`87312d3`](https://github.com/sase-org/sase/commit/87312d38169c699d415a46d2402b379aa03813a6) | fix(bead): stop an agent that a person relaunched when its bead is canceled | [sase-249.1](sase-249.1.md) | 2026-12-25 09:32:14 EST |
| sase--plans | [`sase--plans@cad9861`](https://github.com/sase-org/sase--plans/commit/cad9861d43bf3c6ea09bc17ca2bdd71725097804) | docs(plan): mark the canceled bead epic done | [sase-249.1](sase-249.1.md) | 2026-12-25 09:34:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-249.1.1][1] | Need parent epic context | 1 |
| read-by | [agent:sase-249.1.3.1.1][2] | Need the wider epic context for cancel | 1 |
| read-by | [agent:sase-249.1.3.1.3][3] | Need parent epic decisions | 1 |
| read-by | [agent:sase-249.1.4][4] | Need epic notes and decisions | 1 |
| read-by | [agent:sase-249.1.5][5] | See epic notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.4/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.5/README.md

<!-- sase:referenced-by:end -->
