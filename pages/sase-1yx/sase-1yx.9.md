# Bead: sase-1yx.9 — Go live · epic 4 plan and research modes

[Bead Pages](../README.md) / [sase-1yx](README.md) / sase-1yx.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1n5.md) · **Assignee:** `sase-1yx.9` · **Size:** small
**Created:** 2026-12-15 15:40:25 EST · **Closed:** 2026-12-19 06:47:14 EST
**Plan:** [202612/bob\_loop\_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md)

## Description

rollout-4: one gate installs epic 4 and offers private life areas as explicit opt-ins (default none).

## Notes

[2026-12-19T11:18:56Z · sase-1yx.9--1] ROLLOUT PARTIAL · gate custom-2c563833-582e-4f78-a726-45b92cf8b29f approved. Updated SASE on Athena/Apollo/Mac to 0.19.0+705.gce16d622e with core 0.46.11+1.ge53a65a45 and sase-bob 216271d; Bob CLI 0.10.0+76.g472cc17 is installed on each. Applied shared Delegate and Agents Dash settings on all hosts; enabled plan/research only on Athena, with no private_sources or life areas added. All three sase bob doctor checks are green; Athena note and task preview fixtures both resolve to SASE 🌐 with direct/plan/research allowed. Mac plugin sync completed; Athena bob-navigation-hotkeys synced from landed source commit 345dbd24. Full sync on Athena/Apollo is blocked by bob-ledger-tools deployments stamped from uncommitted build 33dd1c6; no origin commit contains their exact bytes and no source agent is active. Awaiting approval before replacing those two deployed bundles with clean source to enable Agents Dash.

[2026-12-19T11:29:29Z · sase-1yx.9--esc] ROLLOUT PARTIAL UPDATE · Supersedes note #1 on Apollo. After fetching bob-plugins origin/master 4bc50ed518b5, Apollo’s protected build based on 345dbd24 matched the landed files. A targeted normal bob-ledger-tools sync copied 0 files, 3 unchanged, and recorded clean 4bc50ed5. Apollo and Mac list Ledger Tools and Navigation Hotkeys synced and enabled (Mac 345dbd24). Fresh sase bob doctor ok=true on Athena, Apollo and Mac. Athena dispatch ok=true, intake on, no trip, budget 0/12 used, counts failed=1, quiet no_op ticks at 11:27:16Z and 11:28:18Z. No new private areas or protected overwrites. Athena alone still refuses a dry-run against 4bc50ed5. Its uncommitted bob-ledger-tools 1.187.42 at 33dd1c6d (2026-12-17T16:46:56Z, main.js SHA256 6846c15aa8b185d960602f70e14844a6293332e3d04582dab1a4f03ea489a86e) matches its stamp and lacks bob-agents. No originating agent active. All 13 changed JS lines vs base are present in 14e58f24 and 4bc50ed5, including Space hints. The new build retains Agent Card actions. Exact bundle remains protected. Pending Bryan’s Athena-only decision. Leave task-status-cycler alone. Before closing verify dash_agents.md and the remaining manifest steps, rerun aggregate checks, and follow rollout notification or rollback procedure.

[2026-12-19T11:46:12Z · sase-1yx.9--2] PROPOSED FOLLOW-UP: Reconcile the separate protected task-status-cycler build on Athena — the vault-wide Obsidian --deployed-vault pre-check on clean bob-plugins 4bc50ed5 reports task-status-cycler drift both before and after the targeted rollout. Its uncommitted deployment based on 33dd1c6d was explicitly excluded and stayed unchanged. Preserve the local work while reconciling before rerunning that all-plugin check.

[2026-12-19T11:46:18Z · sase-1yx.9--2] PROPOSED FOLLOW-UP: Provide an idempotent Bob command to install the Agents Dash page — the release CLI has no verb to create the standalone dashboard. This rollout used a disposable build of Bob’s native create-only vault_rewrite transaction with the writer pin, lock, sync, verification and no overwrite. A permanent command would simplify future installs.

[2026-12-19T11:46:59Z · sase-1yx.9--2] ROLLOUT LIVE · Epic 4. Gate custom-2c563833-582e-4f78-a726-45b92cf8b29f approved with zero private areas. Gate 31e1b594-2eb7-4a29-8e40-c392a47f605b approved only Athena Ledger Tools. Rechecked 1.187.42 at 33dd1c6d, timestamp, JS hash from note #2 and all 3 asset hashes against the stamp. Backed up all managed files plus stamp to ~/.local/state/bob-cli/plugin-backups/sase-1yx.9-20261219T114303Z/bob-ledger-tools on Athena. After dry-run, bob plugins sync -F -p bob-ledger-tools --no-pull at clean 4bc50ed518b5 copied main.js and styles.css, unchanged manifest. Verified source bytes, backups, clean stamp, enabled, repeat preview 0 copied/3 unchanged, all 11 other plugin rows unchanged. Build check, 66 tests, and isolated real Obsidian startup pre/post passed. Only pre-existing excluded task-status-cycler differs in the all-plugin check. Bob created and verified dash_agents.md on Athena via its native create-only transaction after a fixture refusal test, both syncs OK. Confirmed page parent on every host. No permanent Bob CLI change. All three doctors green at SASE ce16d622e, core e53a65a45, sase-bob 216271db1, Bob 472cc17. Ledger Tools and Navigation Hotkeys synced and enabled on all three. Delegate, Agent Card actions and Agents Dash enabled everywhere. Athena alone dispatches with enforcement, approved launch and plan/research enabled. Five existing destinations, zero private sources. Both synthetic preview forms resolved to sase 🌐 with all three modes allowed. Dispatch healthy at 11:44:39Z and 11:45:40Z, quiet with harvest, no trip, 0/12 used, 0 launches and unchanged failed=1. Chezmoi just check passed (4c056146f81c600f811a0f27e0460b53). One go-live notification sent.

[2026-12-19T11:47:14Z · sase-1yx.9--2] Epic 4 live. Verified Athena-only approved Ledger Tools replacement, full backup, dashboard on all three hosts, clean doctors, both synthetic route previews, healthy dispatch ticks, unchanged privacy scope, isolated Obsidian startup, 66 tests and chezmoi check. No epic symbols. Sent one success notification. Pre-existing task-status-cycler drift is recorded separately and untouched.

## Dependencies

- **Blocks:** [sase-1yx.11](sase-1yx.11.md) ◐ · ⧖ 2026-12-15
- **Depends on:** [sase-1yx.7](sase-1yx.7.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [sase-1yx.8](sase-1yx.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.9.md) | [sase-1yx.9](sase-1yx.9.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1nn][1] | Check current status of rollout phases leading into Epic 5 | 1 |
| read-by | [agent:1no][2] | Check Epic 3 landing status and Epic 4 rollout gate details | 1 |
| read-by | [agent:research.9p.gem][3] | Check exact landed state of Epics 4 and 5 in sase-1yx | 1 |
| read-by | [agent:research.9p.grk][4] | Need go-live constraints for epic 4 plan and research modes | 1 |
| read-by | [agent:sase-1yx.9--2][5] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1zz.6.4.1][6] | Check if concurrent agents touch target test files | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1nn/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1no/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9p.gem/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9p.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.9.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.6.4.1/README.md

<!-- sase:referenced-by:end -->
