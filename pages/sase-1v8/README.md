# Bead: sase-1v8 — Canonical pointer misses lexically indexed artifact dirs when SASE\_HOME has a symlinked ancestor

[Bead Pages](../README.md) / sase-1v8

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1g8.w0--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1g8.w0.md) · **Size:** medium
**Created:** 2026-11-25 17:37:16 EST

## Description

\## Bug

- **Location:** sase _lookup_groups._query_pointer (sase repo) vs sase-core crates/sase_core/src/agent_scan/index/lookup.rs query_pointer_hits and scan_agent_artifact_dir recovery via agent_scan/layout.rs parse_agent_artifact_path

**Repro:** Set SASE_HOME (or ~/.sase) under a symlinked ancestor, index agent artifacts, then look up a bundle by pointer using the canonical (resolved) path. The index query only tries [raw, canonical(raw)] and recovery does a lexical strip_prefix(projects_root), so a canonical pointer that sits under canonical(projects_root) misses both.

**Impact:** Pointer lookups silently miss on hosts where SASE_HOME has a symlinked ancestor (the macOS /var -> /private/var class). Unaffected today on hosts where ~/.sase is not symlinked. Likely fix: rebase a canonical pointer sitting under canonical(projects_root) onto the lexical projects_root before querying and recovering.

---

\## Bug

- **Location:** `sase _lookup_groups._query_pointer; sase-core agent_scan/index/lookup.rs query_pointer_hits, layout.rs parse_agent_artifact_path`

Symlink an ancestor of SASE_HOME, index artifacts, query by canonical pointer path; both index and recovery miss

Pointer lookups miss on hosts with symlinked SASE_HOME ancestors

## Lineage

```mermaid
flowchart TD
    n0["sase-1v8: Canonical pointer misses lexically indexed artifact dirs when SASE_HOME has a symlinked ancestor [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Evaluating bug task beads for ranked fix list | 1 |
| read-by | [agent:research.6j.mus][2] | Review task beads for real bugs for epic ranking | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.mus/README.md

<!-- sase:referenced-by:end -->
