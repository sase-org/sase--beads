# Bead: sase-1nf.10.1 — Make publication drains bounded and recoverable

[Bead Pages](../README.md) / [sase-1nf.10](sase-1nf.10.md) / sase-1nf.10.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1nf.10](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nf.10.md) · **Assignee:** `sase-1nf.10.1.land`
**Created:** 2026-10-20 15:40:51 EDT
**Plan:** [202610/publication\_drain\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202610/publication_drain_fixes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/publication_drain_fixes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 25 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/publication_drain_fixes.md

<!-- sase:links:end -->

## Description

Fix the measured publication failures and prove safe recovery before bulk backlog draining

## Notes

[2026-10-20T23:47:26Z · 9n--3] DISCOVERED ISSUE during conflict repair on paused base fe45b86f28: required sase tool run check e5ef36a8a683509a2f1174167a8eac6d exited 1 at Symvision because all five --epic-symbol entries for sase-1nf.10.1.3 now name a closed phase (closed 2026-10-20T23:42:10Z). The repair changes tests only; Justfile and the entire src tree match HEAD exactly. All earlier check stages passed. The phase close note says its landing cleaned the epic-symbols, so this is a frozen rebase base observing a newer external bead status; please preserve the cleanup in the epic landing. No out-of-scope whitelist edits were included in the repair.

[2026-10-20T23:52:55Z · toobig-8c.test_deck_split_pilot.0] INDEPENDENT REPRODUCTION (2026-10-20): this workspace's just _lint-symvision and final sase tool run check f7aea2cddb7ed22548a3aa728a0468d0 fail on the same five --epic-symbol flags for closed phase sase-1nf.10.1.3 (closed 2026-10-20T23:42:10Z); check stops before tests. The deck split and focused tests pass, and no Justfile or src changes are in the split diff.

[2026-10-22T12:41:24Z · sase-1nf.10.1.9.1.6.land] DISCOVERED ISSUE (from sase-1nf.10.1.9.1.6.3 PROPOSED FOLLOW-UP #1, triaged by the sase-1nf.10.1.9.1.6 land agent): the backup-first stale-replay helper built in sase-1nf.10.1.8 persists stale refusal metadata. Root cause: src/sase/agents_sync/_publication_replay_recovery_backup.py ensure_backup() returns early when the existing progress.json stage is verified/mutation/complete, so a re-report recomputes refused_same_run_divergences() fresh (and reports zero refusals) but never rewrites progress['refused']. Once apply enters a MUTATION_STAGE, _publication_replay_recovery_recover.py resumes from progress.get('refused') instead. Production impact on 2026-10-22: the preserved sase-1nf.10.1.9.1.1 backup re-reported verified with no refusals under the new merge-base policy; apply reset/replayed and committed, the push failed (deploy-key identity, see the SSH task filed from .6.4), and resume was then refused on five stale old-policy refusals. Recovery finished safely with a new backup (/home/bryan/.sase/recovery-backups/bob-cli-replay-sase-1nf.10.1.9.1.6.3). Fix direction: refresh (or refuse on disagreement with) stored refusals when a verified pre-mutation backup is re-reported, and add an interrupted-push/resume fixture to tests/agents_sync/test_publication_replay_recovery.py. Evidence: file:explicit:0a2f73e51e5d9337c3710d44.

[2026-11-08T04:38:00Z · sase-1rq.2.1.4.1.land] DISCOVERED ISSUE (land triage from sase-1rq.2.1.4.1.3 proposals #2, #3, #4): three remaining bounded-drain/streaming defects in the paths phase sase-1nf.10.1.2 owns. (1) TimeoutError subclasses PublicationDrainTimedOut and PublicationCleanupTimedOut are swallowed by fail-open except OSError in git_lock_observe._read_ppid/_linux_holds_lock (and TimeoutError handlers elsewhere); measured drains took ~34s vs 1-5s budget in contention monitor jc6gbkn1bdjd. Current no-lock fast path reduces exposure but does not preserve the alarm. Corroborated sase-xo. (2) Linux _probe_linux scans every /proc entry without applying its caller timeout; phase .3 measured 2.8s with a 1s cleanup budget under 40 burners. Deadline exhaustion must return inconclusive, never owner-free. (3) sdd/_git_runner.py checks stall expiry before consuming already-readable stderr, so scheduler starvation can false-timeout a progressing transfer; corroborated sase-1rf. These precede the contention epic; no standalone duplicate task created. Source review at 539afb211e confirms all three mechanisms remain; phase observations are relayed, not new timing reproductions. Coordinate with the contention remainder if any blocks its zero-failure run.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:17s][1] | Research: find which stranded beads block the WAITING sase-1nv/sase-1nf landers since Nov 1 | 1 |
| read-by | [agent:1hb--code][2] | Need whether bounded publication-drain epic already covers outbox and admission cost | 1 |
| read-by | [agent:9n--3][3] | Confirm active ownership of the closed-phase Symvision exclusions blocking required rebase verification | 1 |
| read-by | [agent:research.5h.cld][4] | check the child epic scope for bounded publication drains vs commit-stage latency | 1 |
| read-by | [agent:research.5h.final][5] | Check overlap of existing beads with commit-stage latency recommendations | 2 |
| read-by | [agent:sase-1nf.10.1.1][6] | Need later-phase consumers so unused facade APIs can be epic-symbol keyed to still-open beads | 2 |
| read-by | [agent:sase-1nf.10.1.2][7] | Need the epic decisions governing this phase | 1 |
| read-by | [agent:sase-1nf.10.1.3][8] | Need epic DECISIONS for phase work | 1 |
| read-by | [agent:sase-1nf.10.1.5][9] | Need epic DECISIONS | 1 |
| read-by | [agent:sase-1nf.10.1.6][10] | Need parent scopes and epic decisions for this phase | 1 |
| read-by | [agent:sase-1nf.10.1.7--2][11] | Check whether the stale sibling epic-symbol lint failure is already tracked by the parent epic | 1 |
| read-by | [agent:sase-1pt.9.1][12] | Check whether the active lint-follow-up phase already owns the clean-base stale epic-symbol errors | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--1][13] | Check whether this triaged mechanism recurred in the py312 contention failures | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--2][13] | Need related contention failure mechanisms if they recur in y3mjfk inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--3][13] | Check whether related contention mechanism recurred in przd5aakw2gc inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--4][13] | Check whether related contention failure beads recur in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--5][13] | Check whether related contention failure family recurred in h1tfhztprh27 | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--6][13] | Check whether those related contention failure families recurred in monitor jt48add3fpnw | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--7][13] | Check whether related contention failure beads recur in this commits-pane inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--8][13] | Check whether related contention beads recur in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--9][13] | Check whether related contention failure beads recurred in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--a][13] | Check whether related contention beads recurred in this inventory | 1 |
| read-by | [agent:sase-1tz.land][14] | Check whether an active bounded-drain epic owns the drain alarm mechanics for flake routing | 1 |
| read-by | [agent:sase-1uj.land][15] | Assess causal epic ownership of publication reserve-budget flake | 1 |
| read-by | [agent:toobig-8c.test_deck_split_pilot.0][16] | Confirm the in-progress publication-drain epic's responsibility for the closed-phase whitelist entries before routing the lint finding | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.17s/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1hb.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.9n.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5h.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5h.final/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.10.1.1/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.10.1.2/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.10.1.3/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.10.1.5/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.10.1.6/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nf.10.1.7.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pt.9.1/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1rq.2.1.4.1.5.2.md
[14]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.land/README.md
[15]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1uj.land/README.md
[16]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8c.test_deck_split_pilot.0/README.md

<!-- sase:referenced-by:end -->
