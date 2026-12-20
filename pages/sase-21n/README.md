# Bead: sase-21n — Fast, Stable Plans and Decisions on the ACE Main Deck

[Bead Pages](../README.md) / sase-21n

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7b.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7b.plan.md) · **Assignee:** `sase-21n.land`
**Created:** 2026-12-19 15:02:03 EST · **Closed:** 2026-12-19 20:43:55 EST
**Plan:** [202612/main\_deck\_fast\_plans\_and\_decisions.md](https://github.com/sase-org/sase--plans/blob/main/202612/main_deck_fast_plans_and_decisions.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/main_deck_fast_plans_and_decisions.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/main_deck_fast_plans_and_decisions.md

<!-- sase:links:end -->

## Description

Deliver proposed plans, Plan Decisions, QUESTIONS, and pending gate callouts in ACE Main Context in 0 ms warm / <100 ms cold without UI-thread I/O, and keep them visible at row 0 across SPREAD and PAGED layout settlement.

## Notes

[2026-12-20T01:00:49Z · sase-21n.land] Landing audit at 4974a9c14f. All three phases closed done with commits 981597b3f1, b4fe4a28b5, 4974a9c14f. All eight child notes reviewed, no NO COMMIT entries, no parent, and no epic-symbol entries. The dual workers, snapshots, responsive ranges, fold defaults, custom-only gate callout and block fallback exist. Non-sticky selection is incomplete. The two intervening commits 4d2ad9de2a (relaunch/cleanup) and 33968893bb (dispatch) add startup footprint alongside the epic but no competing Main renderer. Also inspected the five earlier changes since epic creation and origin/master 3f2f0ccef1 (task-dispatch mypy repair).

All five proposed follow-ups triaged. sase-21n.1 #1 (reviewer requested core indexing) split by storage path. Corroborated the duplicate index.jsonl migration on sase-ls with December 59 MB/331 ms evidence, reopening it to ready. Filed large feature sase-21o, now ready, for indexed member lookup in the other three stores. Existing Rust targeted queries still stream/deserialize on cache misses. sase-21n.1 #2, sase-21n.2 #1 and sase-21n.3 #1 are one external Symvision cache issue. Added one independent +1 to sase-20b. Current sase-bob 7072cfc resolves all five external consumers. Declined a new task for sase-21n.2 #2 because 4d2ad9de2a replaced the ambiguous Jinja fixture and the exact test passes. Independently reported the three unused dispatch exports to their active owner dev-z.1.1 (phase dev-z.1.1.7).

Kept open for a medium landing tale. Mounted navigation changed split focus or replaced Files, first projected hydration submitted nothing and a later one used an obsolete generation. Phase preview warmed only the child, a tools merge masked an answered question, and the pending callout is missing from the reference. 281 focused tests passed and 3 startup tests failed (11,903,615 bytes vs raised 11,899,240 cap and two conflicting cap assertions). Three simulated idle ticks opened no plans. The 240-row benchmark passed its 100 ms ceiling but missed 16 ms on both pre-epic and integrated trees. just check ffd2398b0cba6d4234dc5eb26ee0c4a4 stopped at Symvision with the three ACE public helpers plus the three dispatch exports. Resolve the epic failures, verify actual TALE visibility through settlement, then close normally per the landing tale.

[2026-12-20T01:43:55Z · sase-21n.land--code] Landing audit at 4974a9c14f confirmed three phases closed (981597b3f1, b4fe4a28b5, 4974a9c14f), no parent, no epic-symbols. Integrated transient vs sticky split (no focus/switch for transient, visible Main only, pinned-attempt guard), effective immediate Context with per-pane top reset after plan-bead+questions (headless complete-document allowed, missing cache before worker pending, digest-repeat safe), projected kick binds generation/mode/pin/callback with attempt+Inbox guards, preview warms container composite via select_session_plan_target preserving newest-first order, header cache advances questions_key only on questions lane. Restored 11892280 baseline+4096 cap, deferred header worker off startup (footprint 11896176<11896376), privatized _agent_prefers, lifecycle teardown warms peek cache, preview uses selector. Docs add PENDING GATE location/settlement/exclusions. Tests: 66 focused (landing+budget+preview+fast1), 23 pilot, 9 presentation, 152 block pass. Symvision: no NEW, only KNOWN TaskDispatch trio owned by dev-z.1.1.8/9 (witness ffd2398). Mypy fixed, c128 lint green. Follow-ups: sase-21o Batch2 indexing ready, sase-20b external cache tracked, TaskDispatch to dev-z.1.1.8/9.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-21n.1](sase-21n.1.md) | Zero-I/O first paint, Fast/Slow enrichment isolation, and cache integrity | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [sase-21n.2](sase-21n.2.md) | Session-container responsive sections and pending-gate callout | ✓ closed | small | 2026-12-19 | 1 | 1 |
| [sase-21n.3](sase-21n.3.md) | Main viewport Context protection, non-sticky j/k landing, and Pilot verification | ✓ closed | medium | 2026-12-19 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-21n: Fast, Stable Plans and Decisions on the ACE Main Deck [closed]"]
    n1["sase-21n.1: Zero-I/O first paint, Fast/Slow enrichment isolation, and cache integrity [closed]"]
    n2["sase-21n.2: Session-container responsive sections and pending-gate callout [closed]"]
    n3["sase-21n.3: Main viewport Context protection, non-sticky j/k landing, and Pilot verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21n.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21n.1/README.md) | [sase-21n.1](sase-21n.1.md) | 1 |
| [bbugyi200.athena.sase-21n.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21n.2/README.md) | [sase-21n.2](sase-21n.2.md) | 1 |
| [bbugyi200.athena.sase-21n.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21n.3/README.md) | [sase-21n.3](sase-21n.3.md) | 1 |
| [bbugyi200.athena.sase-21n.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21n.land.md) | [sase-21n](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`981597b`](https://github.com/sase-org/sase/commit/981597b3f14d725c58b68db575491fdeb78ae719) | feat(ace-main-deck): zero-I/O first paint with Fast/Slow enrichment isolation | [sase-21n.1](sase-21n.1.md) | 2026-12-19 16:58:27 EST |
| sase | [`b4fe4a2`](https://github.com/sase-org/sase/commit/b4fe4a28b54caedbd471c0566119a889145e8378) | feat(ace): add session-container responsive ranges and pending-gate callout | [sase-21n.2](sase-21n.2.md) | 2026-12-19 18:36:02 EST |
| sase | [`4974a9c`](https://github.com/sase-org/sase/commit/4974a9c14f559cbac35eb13a5e01d8187ee481db) | feat(tui): protect Context landing and block navigation | [sase-21n.3](sase-21n.3.md) | 2026-12-19 19:44:31 EST |
| sase | [`96ed677`](https://github.com/sase-org/sase/commit/96ed677a28976fb111e198b6ea3124ed4bdd9ef6) | feat(tui): finish Main deck review delivery and land sase-21n | [sase-21n](README.md) | 2026-12-19 20:49:12 EST |
| sase--plans | [`sase--plans@c44875f`](https://github.com/sase-org/sase--plans/commit/c44875f90b1ac690c5338e591abe6b0388f04c9d) | docs(plans): mark main deck plans done for sase-21n landing | [sase-21n](README.md) | 2026-12-19 20:50:36 EST |
