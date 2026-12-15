# Bead: sase-bv — Attribute beads to the agent that created them

[Bead Pages](../README.md) / sase-bv

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bv.land--code`
**Created:** 2026-07-31 09:12:26 EDT · **Closed:** 2026-07-31 11:21:27 EDT
**Plan:** [202607/bead\_created\_by\_attribution.md](https://github.com/sase-org/sase--plans/blob/main/202607/bead_created_by_attribution.md)

## Previously Closed

> ↺ Closed 2026-07-31T15:14:58Z · done
>
> (none)
>
> Reopened 2026-07-31T15:19:53Z by `sase bead open`

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/bead_created_by_attribution.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/bead_created_by_attribution.md

<!-- sase:links:end -->

## Description

Every newly created bead records the SASE agent responsible for it — epic and phase beads carry the agent that proposed the epic plan file, task beads carry the agent (or the human) that created them — and `sase bead show` plus the published bead page render that creator as a link to its `agents` sidecar page.

## Notes

[2026-07-31T15:21:27Z · sase-bv.land] All five phases were read against the source and confirmed landed. sase bead create did not actually record the acting agent because the Rust bead-CLI fast path bypassed handle_bead_create; that was fixed (commit 4fd54a967) and covered by an end-to-end dispatch test through sase.main.entry.main. The superseded SASE_AGENT guard in attribution.py was removed (commit 3a98c68df) after bead sase-bp fixed the hazard at its source. Seven of the nine collected follow-ups (stale sase-bj.3 symvision exemptions, generated provider-skill drift, the missing prompt-to-plan link, model-completion label casing, the prefix_policy privatization, and both bead-page publication performance reports, the last of which was fixed by bead sase-c7 / commit c82eff9a0) were re-verified as already resolved and deliberately not re-filed. Filed sase-ce (stale ACE PNG snapshot goldens) and sase-cf (suite-gate SIGKILL capacity test flake under load) for the two follow-ups that are still open.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-bv.1](sase-bv.1.md) | Record an explicit creator in sase-core bead creation and plan validation | ✓ closed | medium | 2026-07-31 | 1 | 1 |
| [sase-bv.2](sase-bv.2.md) | Add the Python attribution resolver and creator plumbing | ✓ closed | small | 2026-07-31 | 1 | 1 |
| [sase-bv.3](sase-bv.3.md) | Record the creator on every bead creation path | ✓ closed | medium | 2026-07-31 | 1 | 1 |
| [sase-bv.4](sase-bv.4.md) | Render the creator and its agent link in bead detail output | ✓ closed | medium | 2026-07-31 | 1 | 1 |
| [sase-bv.5](sase-bv.5.md) | Render the creator on published bead pages | ✓ closed | small | 2026-07-31 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-bv: Attribute beads to the agent that created them [closed]"]
    n1["sase-bv.1: Record an explicit creator in sase-core bead creation and plan validation [closed]"]
    n2["sase-bv.2: Add the Python attribution resolver and creator plumbing [closed]"]
    n3["sase-bv.3: Record the creator on every bead creation path [closed]"]
    n4["sase-bv.4: Render the creator and its agent link in bead detail output [closed]"]
    n5["sase-bv.5: Render the creator on published bead pages [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-bv.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bv.1/README.md) | [sase-bv.1](sase-bv.1.md) | 1 |
| [bbugyi200.athena.sase-bv.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bv.2/README.md) | [sase-bv.2](sase-bv.2.md) | 1 |
| [bbugyi200.athena.sase-bv.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bv.3/README.md) | [sase-bv.3](sase-bv.3.md) | 1 |
| [bbugyi200.athena.sase-bv.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bv.4/README.md) | [sase-bv.4](sase-bv.4.md) | 1 |
| [bbugyi200.athena.sase-bv.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bv.5/README.md) | [sase-bv.5](sase-bv.5.md) | 1 |
| [bbugyi200.athena.sase-bv.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-bv.land.md) | [sase-bv](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3b08766`](https://github.com/sase-org/sase/commit/3b087669e066c5552adf0154d2d202be45565045) | feat(bead-pages): render bead creators | [sase-bv.5](sase-bv.5.md) | 2026-07-31 09:26:22 EDT |
| sase | [`2c15257`](https://github.com/sase-org/sase/commit/2c152578537e50209de8b6e750d4d179182a5e44) | feat(beads): show creator attribution links | [sase-bv.4](sase-bv.4.md) | 2026-07-31 09:39:42 EDT |
| sase-core | [`sase-core@69429ae`](https://github.com/sase-org/sase-core/commit/69429ae600695e96f7c47e16bfe620bb46db8545) | feat: preserve bead proposal attribution | [sase-bv.1](sase-bv.1.md) | 2026-07-31 09:43:36 EDT |
| sase | [`578e4f5`](https://github.com/sase-org/sase/commit/578e4f5c6499c32d21468734e142ff1c6d092eac) | feat(bead): resolve the acting agent as a bead creator | [sase-bv.2](sase-bv.2.md) | 2026-07-31 10:18:10 EDT |
| sase | [`b2b1e73`](https://github.com/sase-org/sase/commit/b2b1e73d9210383f11b4e61a5ef08fd8bc3a63fc) | feat(beads): attribute creation to the responsible agent | [sase-bv.3](sase-bv.3.md) | 2026-07-31 10:41:56 EDT |
| sase | [`4fd54a9`](https://github.com/sase-org/sase/commit/4fd54a96707a0931b3c86a8c3551a2e0fbed0ea5) | fix(bead): route sase bead create through the attributing handler | [sase-bv](README.md) | 2026-07-31 11:15:17 EDT |
| sase | [`3a98c68`](https://github.com/sase-org/sase/commit/3a98c68df821b90d4445fbb5bff8c132fb42757c) | refactor(bead): remove superseded SASE\_AGENT guard from attribution | [sase-bv](README.md) | 2026-07-31 11:18:44 EDT |
| sase--plans | [`sase--plans@92f9f2c`](https://github.com/sase-org/sase--plans/commit/92f9f2c8b0d485493f7117ba93436571e9e36d09) | docs(plan): mark bead\_created\_by\_attribution epic done | [sase-bv](README.md) | 2026-07-31 11:22:33 EDT |
