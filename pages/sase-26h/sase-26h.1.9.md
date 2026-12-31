# Bead: sase-26h.1.9 — Runs you review in Obsidian

[Bead Pages](../README.md) / [sase-26h.1](sase-26h.1.md) / sase-26h.1.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.plan.md) · **Assignee:** `sase-26h.1.9--1` · **Size:** medium
**Created:** 2026-12-27 23:42:11 EST · **Closed:** 2026-12-29 17:27:35 EST
**Plan:** [202612/standing\_tasks.md](https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md)

## Previously Closed

> ↺ Closed 2026-12-29T22:20:48Z · done
>
> (none)
>
> Reopened 2026-12-29T22:22:20Z by an epic work preclaim

## Description

bob-review: add the plugin hook behind review each, implement it in sase-bob with its add command, and add the bob-cli glossary entry.

## Notes

[2026-12-29T21:15:20Z · sase-26h.1.9] Integration for start, switch and bob-release: runs.review each asks the sase_standing_review entry point (src/sase/standing_review.py, hook standing_review_run) and launches no agents. sase-bob implements it in bob_sase/standing_review.py on add_task with keep=true. bob_sase.standing_tasks.agent false gives the variant without #agent. The job must propose exactly one launch; its prompt, model and effort become the recipe. The request is an OpenRun with review=true, and verdicts of the Bob beads are in axe/standing/<project>--<key>.verdicts.json, which decide_start and decide_verdict add to the history. The verdict comes at the next due check after the Bob bead closed, and no other run starts before it. A start on request (sase-26h.1.7) that goes through launch_standing_run gets the review too; any other launch path must check runs.review itself.

[2026-12-29T21:15:26Z · sase-26h.1.9] FOR bob-release: a merged repair cannot prove itself before the next daily train. If the release watch check still lists the finding at its next due check, a good fix counts as a miss, and two misses set the item aside. Let the check return check_error (cannot tell) while a commit newer than the last failed attempt has not been tried yet. The task goes to the only area or project note that matches bob-cli, so check with sase bob add <bead> --dry-run --keep that exactly one matches. Both sase and sase-bob must be installed on the machine that runs the job.

[2026-12-29T21:30:29Z · sase-26h.1.9] Verified: 23 new sase tests on a real bead store cover asking, finding a task again, no or broken plugins, a crash while asking, fixed, missed, set aside, pause, work sent back, canceled beads, a lagging checkout, and a verdict that never comes. A new sase-bob end-to-end case runs the real sase axe job run with a debug bob: task created, found again, dispatched, closed, in review, judged as missed, and no second task. All 23 cases of that file pass, so a scheduler job can create such a task. The official sase-bob check had 56 failures and 56 errors, all in research tests and the same 113 tests on the clean base: this checkout had no sase-research-artifacts from source. With it, every affected file passes. The bob-cli glossary has the Standing Task strand. No epic symbols. The full sase check runs as host completion.

[2026-12-29T21:30:36Z · sase-26h.1.9] PROPOSED FOLLOW-UP: Make just install-venv in sase-bob install sase-research-artifacts from source — without it 113 unit tests fail with unknown_macro, and with the published 0.2.0 with missing_required_arg, which looks like a product failure.

[2026-12-29T22:20:48Z · sase-26h.1.9--mon] Closed by explicit `sase stitch create -B close` after create_commit landed d3ffaec571 ("feat(axe): let a person review each run of a standing task"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-26h.1.9` if more work remains.

[2026-12-29T22:22:20Z · sase-26h.1.9--mon] STITCH FAILED: host finalization failed (RuntimeError) for run 20261229163117 (sase-26h.1.9--mon); reopening this run's still-current done closes.
Repositories without landing proof: bob-cli (/home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/external/projects/bob-cli; no landing marker).
Repositories landed or discharged: main (commit d3ffaec571d7); sase-bob (commit f455b47ad6c0).
Preserved commit-message paths: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/.sase/finalizers/commit-message-1509815-1798582737476514690.txt; /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/external/projects/bob-cli/.sase/finalizers/commit-message-1509815-1798582921825259581.txt; /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_20/sase/repos/linked/sase-bob/.sase/finalizers/commit-message-1509815-1798582866664644875.txt.
Failure evidence: no-model host completion must not invoke a provider.
Evidence locations: /home/bryan/.sase/projects/gh_sase-org__sase/artifacts/ace-run/202612/29/20261229163117; /home/bryan/.sase/projects/gh_sase-org__sase/rescue/202612/20261229T222219Z-ws20-bob-cli-6d7fcb6abacf/manifest.json.
Bead: sase-26h.1.9
Close event: sase-26h.1:000136:issue_closed:sase-26h.1.9:a8964ad3b26afba20d6627cc9c9a949bf322f7ffd292af8743be17c53378f3fd

[2026-12-29T22:27:21Z · sase-26h.1.9--1] PROPOSED FOLLOW-UP: Let a recovery agent resume a stitch that conflicted during no-model host completion — the checkpoint stays in the monitor run (commit_state.json), so sase stitch create --resume in the successor says "No commit checkpoint found" although the conflict message tells it to run that. Seen on bob-cli, where only the generated line and token counts of sase/memory/README.md conflicted; those counts will conflict whenever two agents edit memory.

[2026-12-29T22:27:35Z · sase-26h.1.9--1] Full sase just check passed (exit 0). sase d3ffaec571 and sase-bob f455b47ad6c0 are on their remotes. The bob-cli glossary commit had hit a rebase conflict in the generated counts of sase/memory/README.md; regenerated with sase memory init, sase memory init --check is clean, and the host lands it with this turn's declaration.

## Dependencies

- **Blocks:** [sase-26h.1.11](sase-26h.1.11.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-26h.1.12](sase-26h.1.12.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [sase-26h.1.6](sase-26h.1.6.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26h.1.9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.9.md) | [sase-26h.1.9](sase-26h.1.9.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d3ffaec`](https://github.com/sase-org/sase/commit/d3ffaec571d70fab57dd8ee95fda00242792e614) | feat(axe): let a person review each run of a standing task | [sase-26h.1.9](sase-26h.1.9.md) | 2026-12-29 17:19:39 EST |
| sase-bob | [`sase-bob@f455b47`](https://github.com/bobs-org/sase-bob/commit/f455b47ad6c05c3407ae3d3a513dcea0c368af90) | feat(standing): make the Bob task for a reviewed run of a standing task | [sase-26h.1.9](sase-26h.1.9.md) | 2026-12-29 17:21:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26h.1.12][1] | Need the Obsidian-reviewed run design | 1 |
| read-by | [agent:sase-26h.1.7--1][2] | How reviewed runs and requested starts should combine | 1 |
| read-by | [agent:sase-26h.1.8][3] | Sibling landing state for the TUI phase | 1 |
| read-by | [agent:sase-26h.1.9--1][4] | Check status and notes after failed host completion | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.12.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.7.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.8/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.9.md

<!-- sase:referenced-by:end -->
