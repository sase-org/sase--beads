# Bead: sase-ef — Disambiguate source-free prompt archive validation

[Bead Pages](../README.md) / sase-ef

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.s7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.s7/README.md) · **Size:** small
**Created:** 2026-08-02 14:28:34 EDT · **Closed:** 2026-08-05 15:01:58 EDT

## Description

Proposed independently by phase beads sase-e7.1 and sase-e7.5 while validating the canonical prompt archive.

Reproduced on 2026-08-02 from /tmp with all SASE launch environment removed (env -i with only HOME, USER, PATH, and TERM): `sase agent prompts validate` exits 1 with `Error: multiple projects matched; pass -p/--project`. `_resolve_target()` in `src/sase/agents/cli_prompts.py` calls `resolve_sync_targets()` without a selector when `_current_project()` is unavailable and raises as soon as more than one project is returned.

Scope: make source-free prompt-archive validation select a project deterministically when that is well-defined, or require `-p/--project` at the top-level validation boundary with actionable behavior, and add regression coverage for a source-free multi-project environment. Do not weaken project disambiguation for mutating prompt-archive commands.

## Lineage

```mermaid
flowchart TD
    n0["sase-ef: Disambiguate source-free prompt archive validation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-18z.3.1--1][1] | Need the candidate report for source-free prompt archive validation | 1 |
| read-by | [agent:sase-1nf.10.1.8][2] | See if the source-free prompt archive bead already tracks the commit publication failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-18z.3.1.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.10.1.8/README.md

<!-- sase:referenced-by:end -->
