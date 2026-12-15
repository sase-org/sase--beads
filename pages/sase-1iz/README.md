# Bead: sase-1iz — sase\_beads.md calls issues.jsonl a generated projection; since sase-1h8.11 it is a git-ignored on-demand export

[Bead Pages](../README.md) / sase-1iz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1h8.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1h8.land.md) · **Size:** xsmall
**Created:** 2026-10-09 06:13:41 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1cy][1] | Both correct sase_beads.md; one memory edit can address both |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1cy/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `sase_beads.md`

In "Store And IDs", replace "`issues.jsonl` is a generated projection." with: "`issues.jsonl` is a git-ignored on-demand export (`sase bead export`), never committed or rewritten per mutation, so never read it as current state."

Apply the same correction to the init memory template src/sase/main/init_memory/templates/memory-sase-beads.template.md (line 19 says "`issues.jsonl` is a generated projection"). Then run `sase memory init`.

Why: since epic sase-1h8 phase sase-1h8.11 (projection-off, ee0021821f + sase-core 7df86f4a), event stores no longer write issues.jsonl on save. The file is in .gitignore and untracked in the beads sidecar, so any local copy may be missing or stale. Found by the sase-1h8 land agent on 2026-10-09. The epic's plan forbade phase workers from editing memory.

## Lineage

```mermaid
flowchart TD
    n0["sase-1iz: sase_beads.md calls issues.jsonl a generated projection; since sase-1h8.11 it is a git-ignored on-demand export [ready]"]
```
