# Bead: sase-ej — Publish agents and beads sidecars asynchronously from an axe chop

[Bead Pages](../README.md) / sase-ej

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sh](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sh/README.md) · **Assignee:** `sase-ej.land`
**Created:** 2026-08-03 06:18:51 EDT · **Closed:** 2026-08-05 15:26:14 EDT
**Plan:** [202608/async\_sidecar\_publication.md](https://github.com/sase-org/sase--plans/blob/main/202608/async_sidecar_publication.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/async_sidecar_publication.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/async_sidecar_publication.md

<!-- sase:links:end -->

## Description

`sase commit` never blocks on agents/beads sidecar publication. It records durable publication requests and returns, while a dedicated axe lumberjack drains those requests, and `just check` stays green while requests are still pending.

## Notes

[2026-08-03T12:15:00Z · sl] DISCOVERED ISSUE: Independent reproduction of ready task sase-cl during post-completion finalizer for commit e257d6b1b. sase_git_commit printed create_commit completed successfully, skipped prompt archive publication because raw_xprompt.md was unavailable, and pushed HEAD to origin/master, then remained CPU-bound for over five minutes in post-commit tracking/publication until interrupted. Ctrl-C traceback showed run_agent_publication_step -> refresh_committed_plan_header -> build_plan_association_index -> resolve_agent_association_url -> get_reserved_family_names -> registry_file_is_stale -> _source_signature -> path.stat. git status stayed clean and HEAD matched origin/master.

[2026-08-03T13:34:05Z · su] DISCOVERED ISSUE: During unrelated family-hood name-collision verification on 2026-08-03, required 'just check' passed formatting, keep-sorted, Ruff, mypy, pyscripts, and changelog, then failed at lint (symvision). Symvision rejected four active-epic whitelist entries as unnecessary because the symbols are now properly used: sase-ej(enqueue_bead_pages_publication), sase-ej(enqueue_committed_agent_publication), sase-ej(enqueue_plan_header_publication), and sase-ej(enqueue_sidecar_push_publication). This blocks repository-wide just check until the stale --epic-symbol entries are removed or otherwise resolved in the owning active epic.

[2026-08-03T14:42:31Z · sase-en.land] DISCOVERED ISSUE: Proposed by sase-en.3 while verifying the single-pass bead detail phase: just check rejected stale Symvision whitelist entries for enqueue_bead_pages_publication, enqueue_committed_agent_publication, enqueue_plan_header_publication, and enqueue_sidecar_push_publication because all four now have proper production uses. This is causally owned by active epic sase-ej and corroborates its existing land-cleanup note; no standalone task should be created.

[2026-08-03T21:00:28Z · sase-f1.land] DISCOVERED ISSUE: Clean-tree baseline for landing sase-f1 on 2026-08-03 fails reproducibly at just check's lint (symvision) stage, confirmed with standalone just _lint-symvision. Symvision reports private cross-module imports in the bead sync split introduced at HEAD 15e4213cc: _AsyncPushHandle, _PushOutcome, _semantic_beads_dir_for_sync, and related _sync_logs/_sync_refresh/_sync_diagnostics helpers are defined privately in src/sase/bead/_sync_*.py and re-exported/imported from src/sase/bead/sync.py. This blocks repository-wide just check before tests and is unrelated to model alias defaults; resolve in the async sidecar publication/bead-sync cleanup by making real cross-module APIs public or keeping private helpers module-local per the Symvision policy.

[2026-08-03T21:38:20Z · sase-ez.land] DISCOVERED ISSUE: Reported by phases sase-ez.4 and sase-ez.5 and re-verified by sase-ez.land on 2026-08-03. The durable publication queue accumulates requests that can never succeed and surfaces them against the wrong project. In the bob-cli project, 'sase agent sync --check -p bob-cli --json' reports four quarantine_diagnostics naming sase-project agents: bbugyi200.athena.sase-ez.4@26bb5c4e78c6 and @aee55cfc5bcf quarantined after 3 attempts, and bbugyi200.athena.sase-ez.5@82727324bd23 and @c2a5be35efbe retired as unpublishable, all with 'could not publish agent hood sase-ez: hood sase-ez has no publishable runs'. Those requests exist only because sase-ez agents committed to bob-cli's beads/plans/agents sidecars during a cross-project migration; the sase-ez hood lives in the sase project and can never be published from bob-cli. The same lane in the sase project currently holds a larger backlog with a different root cause: nine requests failing on 'owner manifest has an invalid shape' or 'file digest mismatch for agents/bbugyi200.athena.chop.refresh_docs.sase.0_753955.2/chat.md' across hoods sase-ez, sase-f1, sase-f2, toobig-1j and toobig-1k, plus a beads-sidecar request quarantined on a git rebase failure with 'duplicate issue_created event for sase-ey'. Two behaviors to fix: do not enqueue (or immediately retire) publication requests for a hood that does not belong to the target project, and make 'sync --check' attribute foreign-hood failures to the owning project instead of the project being checked. Not filed as a standalone task: this is the queue and drain behavior sase-ej.2/.3 built. sase-ez.land deliberately did not clean the bob-cli residue, because 'sase agent sync -d' runs a full sync and sase-ez.4 empirically showed a full bob-cli sync re-synthesizes the retired leaked-prefix agent pages from immutable primary SASE_AGENT commit footers; that inference defect is filed separately.

[2026-08-05T21:35:13Z · sase-fa.5] Recording the mandated close rationale for epic sase-fa's land phase (sase-fa.5): the async sidecar-publication design (durable typed outbox + sidecar_publication axe chop) was reverted because it left the SASE_AGENT commit footer pointing at a page that did not exist when the commit was made — deferring publication to a background lane meant every commit's own provenance link could dangle indefinitely, and the commit message is immutable so a permanently-undrained request left a permanently-broken link. Concretely, the queue was found stuck with 18 quarantined requests and the agents sidecar two days behind. sase-ej.1's scanfix (perf: bound agent registry scans during association builds, c6bed8236) is the one part of this epic that is NOT reverted: it is what actually fixed the commit-hang sase-cl reported, independent of the chop/queue architecture, and epic sase-fa deliberately keeps it. See plans:202608/revert_async_sidecar_publication.md for the full revert rationale and phase-by-phase accounting.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-ej.1](sase-ej.1.md) | Bound the agent-name registry source scan | ✓ closed | medium | 2026-08-03 | 1 | 1 |
| [sase-ej.2](sase-ej.2.md) | Durable sidecar publication queue | ✓ closed | medium | 2026-08-03 | 1 | 1 |
| [sase-ej.3](sase-ej.3.md) | publications lumberjack and sidecar\_publication chop | ✓ closed | medium | 2026-08-03 | 1 | 1 |
| [sase-ej.4](sase-ej.4.md) | Rewire commit and other writers to mark instead of publish | ✓ closed | medium | 2026-08-03 | 1 | 1 |
| [sase-ej.5](sase-ej.5.md) | Keep validation green while publication is pending | ✓ closed | small | 2026-08-03 | 1 | 1 |
| [sase-ej.6](sase-ej.6.md) | Observability, docs, and sase-cl closure | ✓ closed | small | 2026-08-03 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["sase-ej: Publish agents and beads sidecars asynchronously from an axe chop [closed]"]
    n1["sase-ej.1: Bound the agent-name registry source scan [closed]"]
    n2["sase-ej.2: Durable sidecar publication queue [closed]"]
    n3["sase-ej.3: publications lumberjack and sidecar_publication chop [closed]"]
    n4["sase-ej.4: Rewire commit and other writers to mark instead of publish [closed]"]
    n5["sase-ej.5: Keep validation green while publication is pending [closed]"]
    n6["sase-ej.6: Observability, docs, and sase-cl closure [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n6
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
    n3 -.-> n6
    n4 -.-> n5
    n4 -.-> n6
    n5 -.-> n6
```

## Dependencies

- **Blocks:** [sase-f6](../sase-f6/README.md) ✓ · ⧖ 2026-08-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-ej.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ej.1/README.md) | [sase-ej.1](sase-ej.1.md) | 1 |
| [bbugyi200.athena.sase-ej.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ej.2/README.md) | [sase-ej.2](sase-ej.2.md) | 1 |
| [bbugyi200.athena.sase-ej.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ej.3/README.md) | [sase-ej.3](sase-ej.3.md) | 1 |
| [bbugyi200.athena.sase-ej.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ej.4/README.md) | [sase-ej.4](sase-ej.4.md) | 1 |
| [bbugyi200.athena.sase-ej.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ej.5/README.md) | [sase-ej.5](sase-ej.5.md) | 1 |
| [bbugyi200.athena.sase-ej.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ej.6/README.md) | [sase-ej.6](sase-ej.6.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`6e39779`](https://github.com/sase-org/sase/commit/6e397794552c9e7e8e2feb593cb57f7382fd6b37) | feat: add durable sidecar publication queue | [sase-ej.2](sase-ej.2.md) | 2026-08-03 06:53:09 EDT |
| sase | [`0d6ed1a`](https://github.com/sase-org/sase/commit/0d6ed1a194b2cdb8c398399e82fcbcc903ee51f8) | feat(axe): drain queued sidecar publications | [sase-ej.3](sase-ej.3.md) | 2026-08-03 07:39:46 EDT |
| sase | [`3ac2b09`](https://github.com/sase-org/sase/commit/3ac2b097beac842dc02df1edf88704ff87cd351d) | feat: queue interactive sidecar publication | [sase-ej.4](sase-ej.4.md) | 2026-08-03 08:26:38 EDT |
| sase | [`c6bed82`](https://github.com/sase-org/sase/commit/c6bed82365b3fd316637c9bc68aa5ecc2479c7ad) | perf: bound agent registry scans during association builds | [sase-ej.1](sase-ej.1.md) | 2026-08-03 08:40:38 EDT |
| sase | [`1116bcc`](https://github.com/sase-org/sase/commit/1116bccb0a4390e748a4042b9e92bbcb50d991a2) | feat(sdd)!: keep validation green while sidecar publication is pending | [sase-ej.5](sase-ej.5.md) | 2026-08-03 09:18:45 EDT |
| sase | [`6719992`](https://github.com/sase-org/sase/commit/6719992521adee5f78e8b353ab708315503831be) | feat(sidecars): surface publication queue observability | [sase-ej.6](sase-ej.6.md) | 2026-08-03 10:20:19 EDT |
| sase | [`465676c`](https://github.com/sase-org/sase/commit/465676c6916d4087d69e77863bd17e38ce557c59) | refactor(sidecars): rename commit queue publication step | [sase-ej.6](sase-ej.6.md) | 2026-08-03 10:22:39 EDT |
