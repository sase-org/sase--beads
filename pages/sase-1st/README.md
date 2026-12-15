# Bead: sase-1st — Support Antigravity explicit effort with per-model levels and CLI compatibility

[Bead Pages](../README.md) / sase-1st

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ss.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ss.land/README.md) · **Size:** large
**Created:** 2026-11-13 20:24:00 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1l4][1] | Effort base-slug support and catalog reconciliation touch the same agy manifest; preserve compatibility. |
| related | [bead:sase-1lz][2] | Adjacent AgyProvider changes: effort passthrough and instruction delivery should avoid conflicting adapter edits. |
| related | [bead:sase-1sx][3] | Future ladder choices must use fixed-effort slugs until explicit agy effort support is implemented. |
| related | [bead:sase-1wa][4] | sase-1st's per-model agy effort capability maps are the primitive this fix needs; agy effort passthrough changes what 'honored' means |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1l4/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1lz/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1sx/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wa/README.md

<!-- sase:links:end -->

## Description

Proposing bead: sase-1ss.1, PROPOSED FOLLOW-UP note #1. On sase cf7a09f15b, AgyProvider.invocation_option_args passes supported={} to effort_cli_args, rejecting explicit effort. Independently verified agy 1.5.8 --help advertises low|medium|high|xhigh|max. Accepted research records base-slug plus effort success and conflicting slug/effort rejection. Design per-model capability maps (Argon has no xhigh), compatible base-slug catalog entries, a minimum-CLI/version gate, and slug-versus-explicit-effort conflict behavior. Keep existing suffixed selectors working. Shared capability/validation behavior belongs in sase-core; keep Python glue thin. Review decisions:size-alias-effort-ladder and use the memory workflow for any superseding decision. Correct obsolete adapter wording that upstream exposes no effort. Cover invocation argv, unsupported levels, old CLI behavior, aliases and docs. Large because model policy, compatibility, and decision boundaries need planning.

---

\## Feature proposal

Add explicit agy effort routing with per-model validation, stable base slugs, CLI-version compatibility, and tests.

Epic sase-1ss expressly supports fixed-effort Hydrogen slug variants and defers adapter effort passthrough and ladder policy.

## References

- file:explicit:f2c9f2cf6efe4975f5e36cbb

## Lineage

```mermaid
flowchart TD
    n0["sase-1st: Support Antigravity explicit effort with per-model levels and CLI compatibility [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.79.cld][1] | Check whether agy explicit-effort task covers recorded unhonored effort display/restart | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.79.cld/README.md

<!-- sase:referenced-by:end -->
