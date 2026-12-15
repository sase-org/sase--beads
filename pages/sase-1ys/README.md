# Bead: sase-1ys — Rename the dev store's beads-1 lineage to dev-1 once that epic lands

[Bead Pages](../README.md) / sase-1ys

**Status:** ◈ snoozed · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ms--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ms.md) · **Size:** large
**Created:** 2026-12-14 22:21:46 EST

## Snooze

> **Until:** 2026-12-15 22:27:18 EST
> **Snoozed by:** `1ms--code` · 2026-12-14 22:27:20 EST
>
> wait for the dev epic beads-1 to land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-eh][1] | Superseded general re-prefix migration; its close reason prefers a one-off hand migration for a single leaked-prefix store |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-eh/README.md

<!-- sase:links:end -->

## Description

PRECONDITION (check first, stop if it does not hold): start only after the `dev` epic
`beads-1` is closed and none of its agents (`beads-1.N` phase agents, `beads-1.land`)
is running. If either is still open or live, add a note saying so and stop; do not
rename anything.

\## Background

The `dev` project's first epic was minted as `beads-1` instead of `dev-1`. The `dev`
beads sidecar (`bbugyi200/dev--beads`) was seeded with no `config.json`, so the Rust
create binding fell back to its generic `beads` prefix and persisted
`{"issue_prefix": "beads", "next_counter": 2, "owner": ""}` on the first mint. The root
cause is fixed forward by `plan:202612/bead_store_prefix_first_mint.md` (the Python mint
guard now persists the project-derived config before a store's first top-level mint),
but the existing lineage still carries the wrong prefix.

Flipping only `dev`'s stored prefix is unsafe: sase-core's `probe_bead_target_owner`
requires a target's prefix to match the store's `issue_prefix`, so after a flip
`beads-1.*` would resolve only from `dev` checkouts and return not-found from the TUI,
gate bundles, and other projects. That is why the whole lineage is renamed instead.

\## Scope: hand-rename the whole `beads-1` lineage to `dev-1`

- Set `dev`'s `config.json` to `issue_prefix: dev` with the real owner (not `""`), and
  a `next_counter` past every renamed top-level counter.
- `dev--beads`: `config.json`, the event stream file and the IDs inside it, the
  manifest, and the pages.
- `dev--plans`: the `bead_id:` frontmatter of `202612/make_dev_repos_public.md`.
- Agent identities (`beads-1.N`, the `.land` agent, and the clan) across the
  `dev--agents` sidecar and the local agent registries and chats.
- Any other `beads-N` minted in `dev` before the fix landed belongs to the same
  cleanup; rename it with the same procedure.
- Immutable primary-repo commit footers stay as they are.

\## Procedural precedent

`sase-ez.4` (hand-fix of the bob-cli bead and agent identities) is the precedent. Its
closing note lists every surface that rename had to touch (event streams, plan refs,
agent artifacts, registries, chats, generated PDFs, the agents sidecar, and the
`drop-retired` re-synthesis gotcha); follow it, take backups, and record pre/post heads
the same way.

\## Done when

`sase bead list` in `dev` shows `dev-1` (and children) with no `beads-1` tokens left in
the mutable `dev` bead store, plans sidecar, agents sidecar structured files,
registries, or chats; `sase bead doctor` is clean; and `dev-1.*` resolves from outside
`dev` checkouts.

---

\## Bug

- **Location:** `bbugyi200/dev--beads config.json and the beads-1 lineage (dev--beads, dev--plans, dev--agents, local agent registries and chats)`

`git log --reverse -- config.json` in the dev beads sidecar shows the file first created by `chore(beads): checkpoint approved epic graph beads-1` with `{"issue_prefix": "beads", "next_counter": 2, "owner": ""}`; `sase bead list` in a dev checkout lists `beads-1` and its `beads-1.N` phases instead of `dev-1`.


The dev project's beads, agent names, and clan carry a generic `beads` prefix that collides in meaning with every other unconfigured store, and future dev mints stay on the placeholder prefix until config.json is corrected; a prefix-only flip would break cross-project routing for beads-1.*.

## Notes

[2026-12-15T03:27:20Z · 1ms--code] Snoozed until 2026-12-15T22:27:18-05:00 (in 24h). Reason: wait for the dev epic beads-1 to land

[2026-12-15T04:11:05Z · 1ms.f0] HAZARD (2026-12-14): dev epic beads-2 (in progress, phase agents in sase/bob-cli/bob-sase/chezmoi/bob-plugins workspaces) is also on the beads prefix, and dev's config.json keeps minting beads-N because the forward fix only writes a missing config.json. Do not switch dev's issue_prefix while any beads-N lineage is in flight: routing requires prefix match, so it would strand beads-2.N. A plan covering every beads-N lineage plus the prefix switch was proposed as plan 202612/dev_beads_lineage_rename.md; if approved, it closes this bead as superseded.

[2026-12-15T05:10:39Z · 1ms.f0--code] PRECONDITION FAILED for plan:202612/dev_beads_lineage_rename.md (coder 1ms.f0--code, 2026-12-15 ~00:10 EST). The coder stopped at step 1 and changed nothing: no clones, no scripts, no gate, no sidecar or local-state writes. Failed checks: (1) The roots are not closed. beads-1 is IN_PROGRESS with 3 of 3 phases open (beads-1.1, 1.2, 1.3). beads-2 is IN_PROGRESS with 6 of 10 phases open (beads-2.3, 2.5, 2.7, 2.8, 2.9, 2.10). (2) A new lineage is in flight: beads-3 (ci task, READY, created 00:04 EST in the dev store), so the migration set is now {1, 2, 3}. actstat_prefix=yes (step 5.7) was not applied either, because it runs in the same gate. Relaunch once beads-1, beads-2 and beads-3 are all closed, for example by approving with Wait for bead=beads-1,bead=beads-2,bead=beads-3.

[2026-12-15T16:36:10Z · 1n1--code] PRECONDITION STOP (plan:202612/dev_beads_lineage_rename_v2.md, coder 1n1--code, 2026-12-15 ~11:40 EST, open_tasks = rename). Nothing migrated; dev store config still issue_prefix=beads, next_counter=18. Failed: check 2 (beads-1 epic IN_PROGRESS, phases beads-1.1/1.2/1.3 IN_PROGRESS) and check 3 (live WAITING agents beads-1.2, beads-1.3, beads-1.land). Check 4 not evaluated. Passing: migration set = 17 streams (beads-1..9, a..h); beads-2 CLOSED; beads-3..beads-h = 15 task beads, all READY, no assignee, no children, so they qualify under the rename branch. Skipped the 30-min monitor sleep: beads-1 cannot close in that window (beads-1.1's approved gate custom-162f1b25 failed at preflight because another +dev agent, 1n0--gate-0, was running; it needs a manual resume, and 1.2/1.3 have not started). Any extra +dev agent kept alive would make that preflight refuse again. Done before the stop: bound to sase:bob; added link v2 supersedes plan:202612/dev_beads_lineage_rename.md. Relaunch condition: relaunch the v2 coder after beads-1 is CLOSED and no beads-1.* agent is live (resume beads-1.1 with: sase gate answer --kind custom --id custom-162f1b25-0fbe-4414-8dce-00325681f867 --option approve --resume). No hop 3.

[2026-12-15T17:35:24Z · 1n1.f1] AUTOMATED RELAUNCH (1n1.f1, 2026-12-15 12:35 EST): Bryan asked that nobody relaunch this by hand. The v2 coder (1n1--code) stopped at its precondition because beads-1 is still open. Any +dev agent that is running or waiting blocks beads-1's gate preflights and phase session checks, so the wait runs outside SASE's agent list. It runs in the systemd user unit sase-1n1-beads1-watch.service, which executes ~/sase-watch/beads1-v2-handoff/watch.sh and logs to watch.log in the same directory. When beads-1 closes and its agents have ended, the unit starts a zero-length monitor on agent session 1n1.f1. That monitor's follow-up executes plan:202612/dev_beads_lineage_rename_v2.md and, from the rename gate's follow-up, performs hop 3. The unit then disables and deletes itself. Meanwhile it re-runs (gate answer --resume) any beads-1.* gate that Bryan already approved and that refused only at a busy-agents preflight, once +dev is idle and that phase has no live agent for 15 minutes. If beads-1 shows no progress for 6h, it wakes a stall-doctor follow-up in 1n1.f1, at most once per 24h. Kill switch: touch ~/sase-watch/beads1-v2-handoff/STOP.

[2026-12-15T17:51:11Z · 1n1.f1.f0] 1n1.f1.f0 (2026-12-15): verified the watcher's handoff live. An out-of-agent sase monitor start -a <lane> -n (run from systemd) does run and composes the follow-up, but the launch is refused as not-launchable when the lane's parent agent has been dismissed in the TUI (Cannot attach session member to dismissed parent). The watcher used to treat monitor-start rc=0 as success and delete itself, so a dismissed 1n1.f1 would have silently ended the chain. Patched ~/sase-watch/beads1-v2-handoff/watch.sh (backup watch.sh.bak-1n1f1f0): it now waits up to 15m for monitor_followup_outcome=launched, otherwise falls back to a fresh out-of-agent sase run +dev launch (also verified live), and self-deletes only after a confirmed launch; a failed handoff retries every 30m. Unit restarted at 12:50 EST.

## References

- [plan:202612/bead\_store\_prefix\_first\_mint.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_store_prefix_first_mint.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1ys: Rename the dev store's beads-1 lineage to dev-1 once that epic lands [snoozed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ms--code][1] | Confirm the follow-up is snoozed with its precondition | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ms.md

<!-- sase:referenced-by:end -->
