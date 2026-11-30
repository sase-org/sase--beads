# Bead: sase-1w1 — Stop athena's hourly notification storms and surface the faults behind them

[Bead Pages](../README.md) / sase-1w1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1i2.md) · **Assignee:** `sase-1w1.land`
**Created:** 2026-11-29 14:32:02 EST · **Closed:** 2026-11-30 08:59:02 EST
**Plan:** [202611/athena\_notification\_storm\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202611/athena_notification_storm_fixes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/athena_notification_storm_fixes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202611/athena_notification_storm_fixes.md

<!-- sase:links:end -->

## Description

An unchanged failure pages once instead of every hour, a fail-closed retention pause is announced only by its own row, missing-sidecar and wedged-sync faults reach one actionable notification each, remote bead-gate echoes honor the user's delivery rules, and self-healing publication and Telegram blips stop paging, all without touching the roost project that tailnet-29 still owns.

## Notes

[2026-11-30T02:10:35Z · sase-1w1.4] DISCOVERED ISSUE: tests/agents_sync/test_publication_job.py::test_fenced_conversion_failure_quarantines_without_re_ring fails deterministically on e53e8443c5 (sase-1w1.3 onto) with AssertionError at tests/agents_sync/_publication_job_referenced_by.py:186: assert summary.errors == 1. Isolated rerun: 1 failed in 0.04s call. Publication sources are unchanged by sase-1w1.4; sase-1w1.3 closed saying standing transitions stop counting as agent_publication errors and that 42 focused publication tests passed, but this referenced-by quarantine node was not in that focused set. Sidecar alert tests pass. Do not fold a publication assertion fix into the sase-1w1.4 sidecar-alerts stitch.

[2026-11-30T13:22:19Z · sase-1w1.6.1.land] DISCOVERED ISSUE: tests/test_axe_chop_output_contract_retention_prune_real_store.py::test_artifact_run_prune_real_store_protection_warning_deduplicates fails deterministically on master 30de41072d (isolated rerun: AssertionError at line 214, assert 'no_op' == 'check_error'). Cause: sase-1w1.1 commit 1994dfaa0b made a successfully published protection-only pause return status no_op (_protection_pause_only in src/sase/scripts/sase_chop_artifact_run_prune.py) but did not update this real-store test, which still expects check_error for both runs. Independently reported by sase-1w1.6.1.4 (PROPOSED FOLLOW-UP #2) and sase-1w1.6.1.5 (PROPOSED FOLLOW-UP #1); recorded here by the sase-1w1.6.1 land agent instead of a task because sase-1w1.1 is a phase of this active epic. It reds sase just check for every agent.

[2026-11-30T13:58:21Z · sase-1w1.land] POST-INSTALL ACCEPTANCE CHECKLIST (sase-1w1 land agent; read-only; run on athena after the human installs the landed sase, sase-core pin 8d218831, and sase-telegram 171ce24+):

1. prune_quiet (before: 46 digest files since Nov 27 list artifact_run_prune). Command: for f in ~/.sase/axe/error_digests/digest_*.txt; do grep -l "housekeeping/artifact_run_prune" "$f"; done | sort -u | wc -l. Expect: the count stops growing; no digest written after install lists housekeeping/artifact_run_prune while the paused-preview row is live.
2. digest_standing (before: 13 overnight digest rows Nov 28-29, 39 since Nov 27). Command: sase notify list -j --all, count sender=="axe" rows whose dedup_key starts with axe-error-digest:, grouped by local day. Expect: at most 1 digest row per day for an unchanged cause (digest_reminder = daily); repeats show as quiet +1s ("still failing") on the standing row.
3. pub_alerts (before: 3 first-attempt races cleared within 10 min; one row undismissed 22 h). Command: sase notify list -j --all, rows with sender agent-publication / dedup_key agent-publication-standing:. Expect: no row for a failure that clears within 15 min / 3 attempts; a cleared alert row is dismissed.
4. sidecar_alerts (before: roost:__connect__ failures=98, bob-cli:plans 96, sase:plans 1531, nothing announced). Commands: jq . ~/.sase/axe/sidecar_auto_sync_schedule.json (or the axe state dir copy) for last_reason/missing; sase notify list -j --all, sender=="sidecar-auto-sync". Expect: one roost row (dedup sidecar-connect:<roost>:repo_missing) naming the missing repos and the `sase repo init` remedy; one sidecar-sync:<project>:plans row for the bob-cli plans primary until sase-1vu unwedges it; sase:plans should now sync (its untracked decisions sheet landed as plans 2556bd453), so any sase:plans row should dismiss on the next successful sync.
5. onboarding_init: no host number. Check: a gated `sase project create --setup` returns init_pending: true with next_argv, and `sase project show <key>` shows init pending. Roost's journal stays untouched.
6. remote_attention (before, 2026-11-28: 6 remote-attention rows, 9 Telegram selections, 4 for bob-cli-rq). Command: the MEASURE_DAY script in sase-1w1.6 note #1 with MEASURE_DAY set to the first complete local day after install on both hosts. Expect: no remote rows for bead gates of projects this host registers, unique remote bead rows on the beads tab, and no Telegram sends for bead gates covered by the quiet-task-beads-telegram (tab: beads) rule.
7. tab_times: no host number. Check: sase-core test oldest_activity_compares_mixed_offsets_as_instants passes; mixed -05:00/+00:00 rows no longer age a tab ~5 h into the future.
8. telegram_grace (before: 4 historical telegram-degraded:receiver:network_degraded rows). Command: count rows with that dedup_key in ~/.sase/notifications/notifications.jsonl + notifications-archive.jsonl. Expect: still 4 unless an outage outlasts 120 s; credential_unavailable still pages at once.

[2026-11-30T13:58:33Z · sase-1w1.land] Correction to the acceptance checklist item 4: the schedule file is ~/.sase/axe/lumberjacks/sidecar_sync/sidecar_auto_sync_schedule.json (lumberjack_state_dir('sidecar_sync')); read it with jq for last_reason / missing / failures.

[2026-11-30T13:59:02Z · sase-1w1.land] Land verification on master 0c06aed638 + lander fixes. All 8 phases closed (child epic sase-1w1.6.1 landed by its own lander). Reviewed every phase/child note and read the source of the epic commits: sase 1994dfaa0b (.1), c579bd3c57 (.2), e53e8443c5/3d2ea76228/514a3f6962 (.3), b2d84f855d (.4), 01487dadaf (.5), edda833d67/7c4ad0ca05/f82fbf5cb0/30de41072d (.6.1); sase-core b0aadc06, b30da07c, bee95f81, 9da44318, 1c6ba903, 85bcf85e, 8d218831 (pin = 8d218831); sase-telegram 171ce24, a528aae. Confirmed: protection-only prune pause ends no_op with reason protection_unavailable, real failures still check_error; digest standing decider (3h quiet gap, 86400s reannounce per digest_reminder=daily, instant compares) with open/+1 routing and fail-toward-notify fallback; publication clear dismisses, 15 min / 3 attempt opening grace, transitions count as standing not errors; typed SddSidecarRepoMissingError, persisted connect reason, repo_missing label, connect + 6h role-streak rows; init_pending journal/JSON/show/skill (gated_sidecar_creation=no honored); remote bead gates keep_unique with additive context endpoint; tab instants; 120s Telegram grace. Decisions honored.

Integration: non-epic commits since start are 35fd4677cc (publication_standing split; compatible, agents_sync 793 pass) and 0c06aed638 (toobig split of _remote_attention). The split moved _decide_followed_attention_toasts to _remote_attention_notices, which broke the epic's tests/test_dispatch_remote_attention_acceptance.py (AttributeError). Fixed by retargeting that import, as the split did for test_dispatch_attention_toasts.py. Epic note #2 fixed: tests/test_axe_chop_output_contract_retention_prune_real_store.py now expects no_op for the published protection-only pause (sase-1w1.1 intent). Epic note #1 already resolved: test_fenced_conversion_failure_quarantines_without_re_ring passes (514a3f6962). Verification: sase tool run check 9b55a874 passed; the earlier escalated full lane (66cb6e59, 64081 passed) failed only on the acceptance import that is now fixed.

Known leftover: src/sase/dispatch/attention_inbox.py is 1020 lines, over the 1000-line toobig limit (growth from .6.1.3/.6.1.4; sase-1w1.6 note #2), so `just lint` stays red until it is split. Per repo policy (Justfile and lint_and_test.md), the hourly toobig_split routine owns that split; not hand-split here.

Follow-up triage: .3 #3 -> +1 on existing flake sase-1vv. .4 #3 (122 publication schema_version failures) declined: fixed by sase-core 1c6ba903 plus binding rebuild; agents_sync passes. .5 #3 (1h verify-monitor timeout) declined: a single, conditional observation; sase monitor start already accepts an explicit timeout; the phase re-verified green. .8 #3 (close sase-1uh) declined: only the degraded.py item is done; recorded a partial-progress note on sase-1uh. .6.1.x follow-ups were already triaged by the sase-1w1.6.1 lander (sase-1w2 created; sase-1ah DISCOVERED ISSUE; the rest declined as fixed). Post-install acceptance checklist recorded as an epic note. Epic-symbols clean.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1w1.1](sase-1w1.1.md) | Stop artifact\_run\_prune from feeding the error digest while its paused preview is live | ✓ closed | small | 2026-11-29 | 1 | 1 |
| [sase-1w1.2](sase-1w1.2.md) | Give axe error digests standing-cause memory | ✓ closed | medium | 2026-11-29 | 1 | 2 |
| [sase-1w1.3](sase-1w1.3.md) | Settle publication standing alerts on clear and stop double-announcing them | ✓ closed | medium | 2026-11-29 | 1 | 5 |
| [sase-1w1.4](sase-1w1.4.md) | Turn silent sidecar connect and sync failures into one actionable row each | ✓ closed | medium | 2026-11-29 | 1 | 1 |
| [sase-1w1.5](sase-1w1.5.md) | Make a gated project create record and report a pending init | ✓ closed | medium | 2026-11-29 | 1 | 1 |
| [sase-1w1.6](sase-1w1.6.md) | Stop remote-attention echoes of bead gates and honor delivery rules for remote rows | ✓ closed | large | 2026-11-29 | 1 | 0 |
| [sase-1w1.7](sase-1w1.7.md) | Compare notification tab timestamps as instants | ✓ closed | small | 2026-11-29 | 1 | 1 |
| [sase-1w1.8](sase-1w1.8.md) | Give the Telegram network\_degraded notice a grace window | ✓ closed | small | 2026-11-29 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1w1: Stop athena's hourly notification storms and surface the faults behind them [closed]"]
    n1["sase-1w1.1: Stop artifact_run_prune from feeding the error digest while its paused preview is live [closed]"]
    n2["sase-1w1.2: Give axe error digests standing-cause memory [closed]"]
    n3["sase-1w1.3: Settle publication standing alerts on clear and stop double-announcing them [closed]"]
    n4["sase-1w1.4: Turn silent sidecar connect and sync failures into one actionable row each [closed]"]
    n5["sase-1w1.5: Make a gated project create record and report a pending init [closed]"]
    n6["sase-1w1.6: Stop remote-attention echoes of bead gates and honor delivery rules for remote rows [closed]"]
    n7["sase-1w1.6.1: Keep unique remote bead gates without duplicate alerts [closed]"]
    n8["sase-1w1.6.1.1: Define safe bead identity and semantic attention fingerprints [closed]"]
    n9["sase-1w1.6.1.2: Transport attention context through an additive fleet endpoint [closed]"]
    n10["sase-1w1.6.1.3: Suppress local echoes and reconcile semantic changes atomically [closed]"]
    n11["sase-1w1.6.1.4: Apply semantic deduplication and delivery rules to direct toasts [closed]"]
    n12["sase-1w1.6.1.5: Verify upgrade orders and document remote notification delivery [closed]"]
    n13["sase-1w1.7: Compare notification tab timestamps as instants [closed]"]
    n14["sase-1w1.8: Give the Telegram network_degraded notice a grace window [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n6 --> n7
    n7 --> n8
    n7 --> n9
    n7 --> n10
    n7 --> n11
    n7 --> n12
    n0 --> n13
    n0 --> n14
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n11
    n11 -.-> n12
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.1/README.md) | [sase-1w1.1](sase-1w1.1.md) | 1 |
| [bbugyi200.athena.sase-1w1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.2/README.md) | [sase-1w1.2](sase-1w1.2.md) | 2 |
| [bbugyi200.athena.sase-1w1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w1.3.md) | [sase-1w1.3](sase-1w1.3.md) | 5 |
| [bbugyi200.athena.sase-1w1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.4/README.md) | [sase-1w1.4](sase-1w1.4.md) | 1 |
| [bbugyi200.athena.sase-1w1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w1.5.md) | [sase-1w1.5](sase-1w1.5.md) | 1 |
| [bbugyi200.athena.sase-1w1.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w1.6.md) | [sase-1w1.6](sase-1w1.6.md) | 0 |
| [bbugyi200.athena.sase-1w1.6.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.6.1.1/README.md) | [sase-1w1.6.1.1](sase-1w1.6.1.1.md) | 1 |
| [bbugyi200.athena.sase-1w1.6.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.6.1.2/README.md) | [sase-1w1.6.1.2](sase-1w1.6.1.2.md) | 2 |
| [bbugyi200.athena.sase-1w1.6.1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w1.6.1.3.md) | [sase-1w1.6.1.3](sase-1w1.6.1.3.md) | 2 |
| [bbugyi200.athena.sase-1w1.6.1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w1.6.1.4.md) | [sase-1w1.6.1.4](sase-1w1.6.1.4.md) | 1 |
| [bbugyi200.athena.sase-1w1.6.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w1.6.1.5.md) | [sase-1w1.6.1.5](sase-1w1.6.1.5.md) | 2 |
| [bbugyi200.athena.sase-1w1.6.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.6.1.land/README.md) | [sase-1w1.6.1](sase-1w1.6.1.md) | 1 |
| [bbugyi200.athena.sase-1w1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.7/README.md) | [sase-1w1.7](sase-1w1.7.md) | 1 |
| [bbugyi200.athena.sase-1w1.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.8/README.md) | [sase-1w1.8](sase-1w1.8.md) | 1 |
| [bbugyi200.athena.sase-1w1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.land/README.md) | [sase-1w1](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`1994dfa`](https://github.com/sase-org/sase/commit/1994dfaa0b92cd0a29c155efb21f95d486150a7c) | feat(housekeeping): keep artifact\_run\_prune protection pauses out of the error digest | [sase-1w1.1](sase-1w1.1.md) | 2026-11-29 14:50:35 EST |
| sase-core | [`sase-core@b0aadc0`](https://github.com/sase-org/sase-core/commit/b0aadc06393e88a7ece134949921e92ce51ffde2) | feat(publication)!: add standing alert opening grace | [sase-1w1.3](sase-1w1.3.md) | 2026-11-29 15:04:09 EST |
| sase | [`e53e844`](https://github.com/sase-org/sase/commit/e53e8443c597118603e98fcc76996b67fbec85b3) | fix(publication): settle cleared standing alerts | [sase-1w1.3](sase-1w1.3.md) | 2026-11-29 15:06:52 EST |
| sase-core | [`sase-core@b30da07`](https://github.com/sase-org/sase-core/commit/b30da07cdf6b1bf3c0d5740f4731a5d49e4dba05) | fix(notifications): compare tab timestamps as instants | [sase-1w1.7](sase-1w1.7.md) | 2026-11-29 15:35:07 EST |
| sase-telegram | [`sase-telegram@171ce24`](https://github.com/sase-org/sase-telegram/commit/171ce24cb8566f436d940ffac35fa94fc0726e4e) | fix(telegram): grace network\_degraded notices for 120s | [sase-1w1.8](sase-1w1.8.md) | 2026-11-29 15:53:48 EST |
| sase | [`01487da`](https://github.com/sase-org/sase/commit/01487dadaf45b54e6c1b0333b278acf4d54969ab) | feat(project): record and report pending init on gated create | [sase-1w1.5](sase-1w1.5.md) | 2026-11-29 16:21:42 EST |
| sase-core | [`sase-core@bee95f8`](https://github.com/sase-org/sase-core/commit/bee95f815b316faa215c4ea265d1a63b3e4bc1c7) | feat(axe-error): add pure decide\_axe\_error\_digest\_standing decider | [sase-1w1.2](sase-1w1.2.md) | 2026-11-29 16:24:57 EST |
| sase-core | [`sase-core@9da4431`](https://github.com/sase-org/sase-core/commit/9da4431884045eae4301dd61785b175902416cd7) | feat(fleet-attention): add bead identity and semantic context contract | [sase-1w1.6.1.1](sase-1w1.6.1.1.md) | 2026-11-29 16:44:51 EST |
| sase | [`c579bd3`](https://github.com/sase-org/sase/commit/c579bd3c570e2a411def82dd268160a530c843cf) | feat(axe): route error digest notifications through standing memory | [sase-1w1.2](sase-1w1.2.md) | 2026-11-29 17:32:26 EST |
| sase-core | [`sase-core@1c6ba90`](https://github.com/sase-org/sase-core/commit/1c6ba90361290b42ff80feed19e772c6db52c672) | test(publication): use current recovery schema fixtures | [sase-1w1.3](sase-1w1.3.md) | 2026-11-29 17:39:24 EST |
| sase | [`3d2ea76`](https://github.com/sase-org/sase/commit/3d2ea76228c342df6d3a8c05fc85d9010098776c) | fix(publication): honor grace period in pending alert counts | [sase-1w1.3](sase-1w1.3.md) | 2026-11-29 17:41:09 EST |
| sase-core | [`sase-core@85bcf85`](https://github.com/sase-org/sase-core/commit/85bcf85ec46b8bc989a86155e185ee0c459b468f) | feat(fleet): add additive attention context endpoint | [sase-1w1.6.1.2](sase-1w1.6.1.2.md) | 2026-11-29 18:21:51 EST |
| sase | [`edda833`](https://github.com/sase-org/sase/commit/edda833d67f42915f6bf33fcf9b13e9568821faf) | feat(mobile): transport fleet attention context | [sase-1w1.6.1.2](sase-1w1.6.1.2.md) | 2026-11-29 18:23:07 EST |
| sase | [`514a3f6`](https://github.com/sase-org/sase/commit/514a3f69629e86acb9384825fbafa350135050b3) | test(agents\_sync): align publication tests with retry grace | [sase-1w1.3](sase-1w1.3.md) | 2026-11-29 19:37:14 EST |
| sase-core | [`sase-core@8d21883`](https://github.com/sase-org/sase-core/commit/8d2188317ea36dbfd386d9352986a78164877f8a) | feat(inbox): decide remote bead-gate inbox policy in core | [sase-1w1.6.1.3](sase-1w1.6.1.3.md) | 2026-11-29 20:40:11 EST |
| sase | [`7c4ad0c`](https://github.com/sase-org/sase/commit/7c4ad0ca05c0b1ea625bbc19d150dcdbbd114088) | feat(inbox): apply remote bead-gate policy to the durable inbox | [sase-1w1.6.1.3](sase-1w1.6.1.3.md) | 2026-11-29 20:41:23 EST |
| sase | [`b2d84f8`](https://github.com/sase-org/sase/commit/b2d84f855d8de7c46d153391c502b77bff9ea607) | feat(sidecar): raise standing alerts for missing and skipped sidecars | [sase-1w1.4](sase-1w1.4.md) | 2026-11-29 21:13:17 EST |
| sase | [`f82fbf5`](https://github.com/sase-org/sase/commit/f82fbf5cb0ad4d95b618570dce07cca52570c803) | feat(dispatch): resolve direct remote toasts through inbox projection and rules | [sase-1w1.6.1.4](sase-1w1.6.1.4.md) | 2026-11-29 22:13:41 EST |
| sase | [`30de410`](https://github.com/sase-org/sase/commit/30de41072d99039019e23d2d6af470fe88dc8c48) | feat(dispatch): verify remote attention acceptance | [sase-1w1.6.1.5](sase-1w1.6.1.5.md) | 2026-11-30 08:06:11 EST |
| sase-telegram | [`sase-telegram@a528aae`](https://github.com/sase-org/sase-telegram/commit/a528aaebe09407e6d3006b3d181d460114c1b91b) | test(telegram): cover remote attention eligibility | [sase-1w1.6.1.5](sase-1w1.6.1.5.md) | 2026-11-30 08:07:12 EST |
| sase--plans | [`sase--plans@1c47b34`](https://github.com/sase-org/sase--plans/commit/1c47b34b8adbc0b091f4499bcba59305ad851791) | chore(plans): mark remote\_attention\_delivery epic plan done | [sase-1w1.6.1](sase-1w1.6.1.md) | 2026-11-30 08:24:46 EST |
| sase | [`0977469`](https://github.com/sase-org/sase/commit/09774696f2622021255a7d79b8bfe021be43e538) | test: align sase-1w1 landing tests with prune no\_op and split remote attention notices | [sase-1w1](README.md) | 2026-11-30 09:01:15 EST |
| sase--plans | [`sase--plans@b05c4e0`](https://github.com/sase-org/sase--plans/commit/b05c4e08f64218a60e60013e69972466d9fb54e8) | chore(plans): mark athena\_notification\_storm\_fixes done after sase-1w1 landed | [sase-1w1](README.md) | 2026-11-30 09:02:08 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w1.1][1] | need epic plan context | 1 |
| read-by | [agent:sase-1w1.2][2] | parent epic context | 1 |
| read-by | [agent:sase-1w1.6.1.land][3] | Check whether the artifact_run_prune test regression from sase-1w1.1 is already recorded on the active epic | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.6.1.land/README.md

<!-- sase:referenced-by:end -->
