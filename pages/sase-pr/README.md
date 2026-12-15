# Bead: sase-pr — tests/completion/test\_snapshot.py drift nodes flake under check-full's full parallel lane

[Bead Pages](../README.md) / sase-pr

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.05z--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.05z.md) · **Size:** small
**Created:** 2026-08-18 09:43:32 EDT · **Closed:** 2026-09-06 15:19:00 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-oc][1] | closed epic that hit and understood the same cli_spec.json drift mechanism for a different instance (the epic-symbols node from fa1948437 vs phase sase-oc.1's stale snapshot). |
| related | [bead:sase-p3.14][2] | independently flagged the same two nodes as a PROPOSED FOLLOW-UP on 2026-08-18T08:09:50Z; epic sase-p3 has not yet landed to triage that note into a task bead. |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-oc/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-p3/sase-p3.14.md

<!-- sase:links:end -->

## Description

Discovered while landing an unrelated agent-role phase-label rename (docs/ace.md + prompt_panel widgets) via just check-full in workspace sase_13.

REPRODUCTION: tests/completion/test_snapshot.py::test_checked_in_snapshot_has_no_drift and ::test_current_structural_view_matches_checked_in_snapshot both pass in isolation on current HEAD (.venv/bin/python -m pytest -p no:randomly -q tests/completion/test_snapshot.py -- 2 passed), and 'just sync-completion-spec' (tools/sync_completion_spec --write) produces no diff against the checked-in cli_spec.json. selection-health's durable record store (/home/bryan/.sase/test-selection/gh_sase-org__sase/) holds two recent full-run failure records for both nodes -- 20260818T114432Z-134839e82d2e-650306-full-run.json (recorded_at 2026-08-18T11:50:27Z) and 20260818T120830Z-134839e82d2e-1244116-full-run.json (recorded_at 2026-08-18T12:14:36Z) -- both stamped head=134839e82d2e (a commit that already contains the epic-symbols fix from 1482fc1dc, verified an ancestor via git merge-base --is-ancestor) but tree_dirty=true, i.e. the recording workspace had uncommitted local changes to CLI/argparse surface at the time.

ROOT CAUSE: cli_spec.json is a checked-in structural snapshot of the argparse tree (tests/completion/test_snapshot.py); any workspace with uncommitted CLI-surface changes, or any commit that adds argparse surface without also running 'just sync-completion-spec' in the same commit, makes the node fail there without that being a defect in the node itself. Epic sase-oc (closed) hit and understood the same underlying mechanism for a different drift instance (the .root.subcommands[bead].subcommands[epic-symbols] node from fa1948437 vs phase sase-oc.1's stale snapshot); this is the same class recurring, not a new bug. Phase bead sase-p3.14 independently flagged the same two nodes (plus 3 others already tracked elsewhere) as a PROPOSED FOLLOW-UP on 2026-08-18T08:09:50Z, corroborating this is cross-workspace noise, not something caused by this workspace's change.

IMPACT: blocks 'just selection-health --fail-on-new-flake' (the last gate of 'just check-full') for every unrelated change landing while the durable store still holds these dirty-tree records, even though the checked-in snapshot is not actually stale on any clean tree tested.

---

\## Flake report

- **Test:** `tests/completion/test_snapshot.py::test_checked_in_snapshot_has_no_drift`
- **Repro:** `.venv/bin/python -m pytest -p no:randomly -q tests/completion/test_snapshot.py`

Fails only in full-run records with tree_dirty=true (uncommitted local CLI changes in the recording workspace); passes in isolation and against the checked-in snapshot on every clean tree tested, including current HEAD. The sibling node test_current_structural_view_matches_checked_in_snapshot fails/passes identically in the same records -- same root cause, tracked together here rather than as a second bead.

## Notes

[2026-08-18T13:43:51Z · 05z--2] RELATED: sase-oc — closed epic that hit and understood the same cli_spec.json drift mechanism for a different instance (the epic-symbols node from fa1948437 vs phase sase-oc.1's stale snapshot).

[2026-08-18T13:44:07Z · 05z--2] RELATED: sase-p3.14 — independently flagged the same two nodes as a PROPOSED FOLLOW-UP on 2026-08-18T08:09:50Z; epic sase-p3 has not yet landed to triage that note into a task bead.

[2026-08-19T20:42:07Z · sase-qx.land] RELATED: sase-qx.2 / sase-qx.4 / sase-qx.5 — three sase-qx phases proposed the same two tests/completion/test_snapshot.py nodes as follow-up (cli_spec.json drift / monitor-start description_digest). Routed here rather than a new task. On this land-agent tree, both nodes passed in isolation (2 passed in 7.88s via pytest -p no:randomly). Did not reproduce live drift, so no +1.

[2026-08-25T22:03:58Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-oc

[2026-08-25T22:04:00Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-p3.14

## +1 Evidence

> **+1** by `06j` · 2026-08-18 14:37:29 EDT
> **Observed since:** 2026-08-18 13:59:55 EDT
>
> Independently reproduced while implementing tribe_panel_settled_monitor_gear.md (unrelated tree, no CLI/argparse changes in this diff). Discrepancy worth flagging: this bead's diagnosis says the two nodes pass in isolation on a clean HEAD and 'just sync-completion-spec' produces no diff -- but on my workspace's clean master HEAD (4cf7672bd, git stash of my unrelated changes), tools/sync_completion_spec reports real drift every time (not just in full-parallel-lane dirty-tree records), and both nodes fail in isolation too: .venv/bin/python -m pytest tests/completion/test_snapshot.py::test_checked_in_snapshot_has_no_drift tests/completion/test_snapshot.py::test_current_structural_view_matches_checked_in_snapshot -q -> 2 failed, reproduced twice. My origin/master is 4 commits ahead of my local HEAD, so this may be a real regression that landed after this bead's original 09:43 EDT report rather than the described dirty-tree flake. Worth re-checking whether the checked-in cli_spec.json still matches current argparse surface before assuming this is cross-workspace noise.

> **+1** by `sase-r0.land` · 2026-08-19 18:14:11 EDT
> **Observed since:** 2026-08-19 18:04:59 EDT
>
> PROPOSED BY sase-r0.1 and sase-r0.2 while landing tmux Agent. Both phases saw tests/completion/test_snapshot.py::test_checked_in_snapshot_has_no_drift and ::test_current_structural_view_matches_checked_in_snapshot fail after just check escalated (Justfile/schema/default_config.yml). r0.1: fails on this tree even with no local CLI changes and also fails on a clean tree. r0.2: argparse-tree vs snapshot key-order drift, not caused by llm_interactive_cli. Independent of the original dirty-tree diagnosis; matches the later isolation-fail evidence already on this bead.

> **+1** by `sase-r1.land` · 2026-08-19 18:32:12 EDT
> **Observed since:** 2026-08-19 18:21:52 EDT
>
> PROPOSED BY sase-r1.1, sase-r1.2, sase-r1.3, and sase-r1.4 while landing the Update panel. Each phase saw tests/completion/test_snapshot.py::test_checked_in_snapshot_has_no_drift and ::test_current_structural_view_matches_checked_in_snapshot fail after just check escalated (Justfile / core-identity). None of those phases changed the CLI argparse tree. Same two nodes already tracked here; routed as corroboration rather than a new task.

> **+1** by `0cq` · 2026-08-24 14:41:33 EDT
> **Observed since:** 2026-08-24 13:54:58 EDT
>
> During unrelated Artifacts query-history implementation at HEAD f72ff9f38, just check escalated to the full pytest lane (core-identity-changed) and failed tests/completion/test_snapshot.py::test_checked_in_snapshot_has_no_drift plus tests/completion/test_snapshot.py::test_current_structural_view_matches_checked_in_snapshot. Focused rerun of those two nodes still fails, while my diff has no CLI/argparse or completion snapshot changes. Same duplicate drift class as this task; no new task created.

> **+1** by `sase-tt.land` · 2026-08-25 18:10:22 EDT
> **Observed since:** 2026-08-25 17:33:01 EDT
>
> Reproduced deterministically on clean master f56cf4333 (no local changes at the time), in isolation and not only under the parallel lane: .venv/bin/python -m pytest -q -p no:randomly tests/completion/test_snapshot.py -> 2 failed (test_checked_in_snapshot_has_no_drift, test_current_structural_view_matches_checked_in_snapshot). This confirms 06j's 2026-08-18 +1 discrepancy: the drift is real, not a dirty-tree recording artifact. Root cause for THIS instance is identified: commit 1282c7a8c 'feat(artifact-cli): add artifact link relation subcommand' (phase sase-tw.5 of in-progress epic sase-tw) added the 'sase artifact link relation' subparser and its 'list' child without regenerating cli_spec.json. Diffed current_structural_view() against the checked-in snapshot: the entire delta is the new .root.subcommands[artifact].subcommands[link].subcommands[relation] subtree and nothing else. 'just sync-completion-spec' fixes it. The same commit also breaks tests/main/test_artifact_handler.py::test_public_long_options_are_alphabetical_and_have_short_aliases, which hardcodes link subcommands == ['add','list','migrate-notes','rm']. Found while landing epic sase-tt; originally proposed on bead sase-tt.8. Not caused by sase-tt -- verified pre-existing before that epic's land diff. Also recorded as a DISCOVERED ISSUE on epic sase-tw, which owns the causing commit.

## Lineage

```mermaid
flowchart TD
    n0["sase-pr: tests/completion/test_snapshot.py drift nodes flake under check-full's full parallel lane [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1pj.5.1.3][1] | Need verify the existing snapshot-drift task before citing it | 1 |
| read-by | [agent:sase-1tz.4.1.4][2] | Check whether the existing completion snapshot flake task tracks this clean-base drift | 1 |
| read-by | [agent:sase-1uj.land][3] | Compare completion snapshot proposal to existing report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pj.5.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.4.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1uj.land/README.md

<!-- sase:referenced-by:end -->
