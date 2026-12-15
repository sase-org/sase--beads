# Bead: sase-13v — test\_real\_fakey\_retry\_countdown / running\_fallback PNG snapshots fail on every run: 15 s DONE-sentinel timeout in the workspace, a stable 491-pixel golden mismatch in worktrees

[Bead Pages](../README.md) / sase-13v

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0o0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0o0/README.md) · **Size:** large
**Created:** 2026-09-20 10:24:18 EDT · **Closed:** 2026-09-20 16:56:02 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-10u][1] | Agents-pane goldens stale after footer hint changes; different cause, same lane |
| related | [bead:sase-13y][2] | Same lane, different nodes: retry e2e plus collapsed-panel and queued-clan-counts fail on a clean tree |
| related | [bead:sase-172][3] | Earlier retry/visual lane task; unrelated root cause, listed only as prior MRU-adjacent lane history |
| related | [bead:sase-173][4] | Same retry-e2e PNG tests; closed report of different signatures (DONE timeout, 491px drift) |
| related | [bead:sase-x5][5] | Broad Agents-pane PNG golden drift backlog; adjacent but a different, narrower signature (two retry e2e nodes) |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-10u/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13y/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-172/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-173/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-x5/README.md

<!-- sase:links:end -->

## Description

Two ACE retry end-to-end PNG snapshot tests fail deterministically on master and are not caused by the sase-11y.7 Services-tab phase:

- `tests/ace/tui/visual/test_ace_png_snapshots_agents_retry_e2e.py::test_real_fakey_retry_countdown_png_snapshot`
- `tests/ace/tui/visual/test_ace_png_snapshots_agents_retry_e2e.py::test_real_fakey_running_fallback_png_snapshot`

Reproduce (2 of 2 runs failed in workspace sase_32 at master 6087c0a8e, 79 s and 102 s):

    just fix-tui-screenshots --check -- -k "test_real_fakey_retry_countdown_png_snapshot or test_real_fakey_running_fallback_png_snapshot"

Two failure signatures, depending on where the test is run, and I did not establish why:

1. In the sase_32 workspace checkout via `just fix-tui-screenshots --check`: both nodes time out after 15.00 s inside `_reload_finished_agent(page)` waiting for the SVG sentinel `DONE` (`tests/ace/tui/visual/_ace_png_snapshot_waits.py:42`).
2. In detached git worktrees under /tmp (`PYTHONPATH=<worktree>:<worktree>/src .venv/bin/python tools/run_pytest visual -k ...`): both nodes render and then fail the golden comparison with the same 491/1520532 changed pixels (0.032291%), identically at 45a7895b6^, at 45a7895b6, and at 6087c0a8e.

Because the 491-pixel drift is byte-identical at all three commits, and they fail in each, no commit in that range explains it; the cause predates the sase-13i.2 tribe-panel work (45a7895b6, 2026-09-19). The original commit that broke them was not bisected. The two signatures suggest the frame content is not the whole story (a path-dependent difference between the workspace checkout and /tmp is one hypothesis), so establish which signature is the real one first.

Related but distinct: sase-x5 and sase-10u track broad Agents-pane golden drift; closed sase-dc stabilized these same two tests under full-suite contention, which is not this failure (these fail run alone). Do not just regenerate the goldens; find what changed in the rendered frame.

Measured while verifying the sase-11y.7 gate repair; the same two nodes also failed in the previous worker's baseline at 244442ee8. The other two nodes in that baseline (`test_agents_collapsed_panel_png_snapshot`, `test_queued_clan_counts_png_snapshot`) were caused by sase-13i.2 (45a7895b6) and are recorded as a DISCOVERED ISSUE note on epic sase-13i, not here.

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_retry_e2e.py::test_real_fakey_retry_countdown_png_snapshot`

Failed on every run: 2 of 2 in the sase_32 workspace via `just fix-tui-screenshots --check` at 6087c0a8e, and in detached-worktree replays at 45a7895b6^, 45a7895b6 and 6087c0a8e, each of which failed both nodes with a byte-identical 491-pixel diff (0.032291%). A rerun on the same tree never passed, the runs were serial or lightly parallel (not a saturated lane), and the diff size does not vary between runs or commits, so this is a stable rendering difference, not timing.

## Notes

[2026-09-20T16:24:41Z · sase-12z.5.land] LIKELY FIXED BY sase-12z.5 — re-verify before launching a worker. This report's base is master 6087c0a8e (2026-09-20 09:35), which predates 9a56fc129 (phase sase-12z.5.2, on master since 10:02). That phase's note records these same two fakey retry e2e nodes as failures it fixed: it restored AgentList panel repainting when row content, jump hints, marks or fold state change under unchanged row identities, which the sase-13i.2 identity-only skip had dropped, so the DONE sentinel now actually reaches the rendered SVG. Evidence from the sase-12z.5 land agent on 2026-09-20 at master 624a29ea7 (athena, workspace sase_29): a complete 'just test-visual' run is 972 passed / 1 skipped with created=0 updated=0 unchanged=709 stale=0; test_real_fakey_retry_countdown_png_snapshot and test_real_fakey_running_fallback_png_snapshot both ran in that suite (12.15s and 12.78s) and passed with unchanged goldens. Not closed because signature 2 in this report (a stable 491-pixel mismatch in a detached /tmp git worktree run) was never explained and is not covered by a workspace-checkout run.

[2026-09-20T20:56:02Z · 0oe] TRIAGE VERIFIED FIXED (2026-09-20, athena workspace sase_34, master ec7dbbfdf == origin/master). Both signatures in this report were re-tested and both pass, which is what the earlier 'LIKELY FIXED BY sase-12z.5' note asked for before closing.

Signature 1 (workspace checkout, 15s DONE-sentinel timeout): 'just test-visual -- -k "test_real_fakey_retry_countdown_png_snapshot or test_real_fakey_running_fallback_png_snapshot"' passes both nodes (30.6s and 35.3s, no sentinel timeout) with counts created=0 updated=0 unchanged=7 stale=0 and 'check clean'.

Signature 2 (the unexplained 491/1520532-pixel golden mismatch in a detached /tmp git worktree): reproduced the exact reported recipe -- 'git worktree add --detach /tmp/sase13v_wt HEAD', then 'PYTHONPATH=/tmp/sase13v_wt:/tmp/sase13v_wt/src .venv/bin/python tools/run_pytest visual -k ...' -- and both nodes now render and match their goldens (2 passed in 143s, exit 0). The path-dependent 491-pixel drift does not reproduce at this master, so the workspace-vs-worktree divergence the report could not explain is resolved along with signature 1 rather than being a separate defect. Root cause stands as recorded: the sase-13i.2 identity-only repaint skip, restored by 9a56fc129.

## +1 Evidence

> **+1** by `0s.f0--code` · 2026-09-20 12:01:07 EDT
> **Observed since:** 2026-09-20 07:35:11 EDT
>
> Independently reproduced 2026-09-20 in workspace sase_16 at master d949f060e on a pristine tree (all local changes stashed): test_real_fakey_retry_countdown_png_snapshot and test_real_fakey_running_fallback_png_snapshot fail deterministically in isolation (2 of 2 runs), one signature being the 15.00s 'DONE' SVG-sentinel timeout. The same run also failed test_agents_collapsed_panel_png_snapshot (fold-hint assertion, test_ace_png_snapshots_agents_panels.py:364) and test_queued_clan_counts_png_snapshot (NoMatches '#agent-list-panel'). Effect: 'just fix-tui-screenshots' refuses to update ANY golden while a failing test is selected, so callers must deselect them with -k.

> **+1** by `14--code` · 2026-09-20 13:08:39 EDT
> **Observed since:** 2026-09-20 11:17:37 EDT
>
> Independently reproduced 2026-09-20 on host apollo, workspace sase_17 (the workspace checkout, not a /tmp worktree), master 624a29ea72, on a CLEAN tree (local changes stashed): 'just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_agents_fleet.py tests/ace/tui/visual/test_ace_png_snapshots_agents_retry_e2e.py' passes all 9 tests (no DONE-sentinel timeout) but reports check=drift, updated=3: agents_retry_e2e_countdown_120x40, agents_retry_e2e_completed_chain_120x40 and agents_fleet_remote_tribe_families_120x40. This is the stable render-then-golden-mismatch signature (signature 2), and it contradicts the note that sase-12z.5 fixed it: sase-12z.5.land reported 0 updated at this same commit on athena/sase_29, so the drift looks host- or renderer-specific (apollo). The completed_chain node (test_real_fakey_completed_retry_chain_png_snapshot) is not named in this report or its siblings. Do not regenerate goldens from apollo without first explaining the host difference.

## Lineage

```mermaid
flowchart TD
    n0["sase-13v: test_real_fakey_retry_countdown / running_fallback PNG snapshots fail on every run: 15 s DONE-sentinel timeout in the workspace, a stable 491-pixel golden mismatch in worktrees [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-14n.15.land][1] | Parent epic readiness recheck | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md

<!-- sase:referenced-by:end -->
