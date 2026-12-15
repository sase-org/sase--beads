# Bead: sase-lp — sase bead doctor --fix-design-refs takes ~2 hours for 456 beads because it updates and flushes one bead at a time

[Bead Pages](../README.md) / sase-lp

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ky.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ky.land/README.md) · **Size:** large
**Created:** 2026-08-13 20:15:47 EDT · **Closed:** 2026-08-14 10:47:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-li][1] | 'Concurrent bead sync can silently delete an event from a shared event stream' touches the same bead event-stream write path; a batched apply that appends one event instead of 456 changes the concurrency window this bead's fix would run... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-li/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-ky.3 (epic sase-ky, plan @plan:202608/plan_ref_kind_rename.md) as a PROPOSED FOLLOW-UP on 2026-08-13T21:01:10Z; filed by sase-ky.land after search and the one-week task sweep found no duplicate (sase-f9 is about CLEARING stale design/artifact refs, not about the apply path's cost).

REPRODUCTION: running 'sase bead doctor --fix-design-refs' on this machine's bead store to migrate the legacy plans: design-ref spelling to plan: correctly repaired 456 event-backed design references but took roughly two hours of wall clock to do it.

ROOT CAUSE: src/sase/bead/cli_admin.py:99-103 applies the repairs with a per-bead loop -- 'for repair in preview.repairs: mutation.project.update(repair.bead_id, design=repair.new_reference)' -- inside a single bead_store_mutation. Each update writes its own event and flushes its own projection change, so the cost is 456 sequential write/flush round trips rather than one batched write. The existing batch path does not help here: 'sase bead update' accepts several bead IDs but applies the SAME field values to all of them, whereas a design-ref repair needs a different design value per bead.

WHY IT MATTERS: this is the supported migration path for legacy design references, and it is the only one. A two-hour foreground run is long enough that an agent will be killed, interrupted, or will work around it, and any future ref-kind or bead-ID migration touching the whole store pays the same cost. sase-ky.3 had to babysit it to completion.

SCOPE: add an apply path that writes N differing per-bead design values in one batched store mutation -- one event append and one projection flush for the whole repair set -- and route --fix-design-refs through it. Note this likely crosses the Rust core boundary: 'mutation.project.update' is the core-backed bead update, so the batched-heterogeneous-update API probably belongs in ../sase-core/crates/sase_core with a new binding and wire, with cli_admin.py as the caller. Confirm first whether an existing core batch primitive can already take per-item field values before adding one. Cover with a test that the repair set is applied atomically and that a mid-run failure leaves no partial projection, and record the before/after timing on a store of comparable size.

## Notes

[2026-08-14T00:16:42Z · sase-ky.land] RELATED: sase-li — 'Concurrent bead sync can silently delete an event from a shared event stream' touches the same bead event-stream write path; a batched apply that appends one event instead of 456 changes the concurrency window this bead's fix would run in, so the two fixes may interact.

[2026-08-14T14:47:55Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest; master 443566f7d, workspace sase_13). Verified still live in-tree, and closed on priority rather than on staleness: sase-je (src/sase/ace/restore.py:220 still passes base_name positionally while 'sase stitch create --help' shows only [-n NAME], so sase restore still fails end to end -- cheap, well-scoped fix if you want it back) and sase-ca (sase memory read generated_skills.md still carries the 'Commit Skills per Runtime' table asserting /sase_hg_commit is Gemini-only, contradicting Tier-1 Uniform Agent Runtimes; editing a memory note needs explicit owner approval anyway, so this cannot be worked unattended). Closed as low-reach: sase-jv, sase-l5 (repo resolution from a numbered workspace), sase-kb (one commit's rebase conflict in the plans repo, worktree clean afterwards), sase-l0 (memory init --no-commit blast radius), sase-lq (Grok Build double-loads AGENTS.md + CLAUDE.md -- duplicate instructions, not wrong ones), sase-lp (a ~2h one-shot migration that has already been run). sase-ks is additionally superseded in substance: commit 9df15dbe2 made LaunchSelection the single consuming boundary for pooled aliases and reconciles root agent_meta.json, prompt_step_*.json, and chat metadata against the model actually invoked. Re-file any of these with a +1 if it bites during real work.

[2026-08-25T22:00:17Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-li

## Lineage

```mermaid
flowchart TD
    n0["sase-lp: sase bead doctor --fix-design-refs takes ~2 hours for 456 beads because it updates and flushes one bead at a time [closed]"]
```
