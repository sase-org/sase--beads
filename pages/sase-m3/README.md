# Bead: sase-m3 — docs/getting\_started.md still uses overloaded 'explicit-only' Muse/Grok wording missed by muse\_documentation\_wording plan

[Bead Pages](../README.md) / sase-m3

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.01f.f2--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.01f.f2.md) · **Size:** xsmall
**Created:** 2026-08-14 13:11:28 EDT · **Closed:** 2026-08-24 13:27:15 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-pf][1] | also a docs-drift bead touching docs/xprompt.md among other files; check for overlap before editing. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pf/README.md

<!-- sase:links:end -->

## Description

docs/getting_started.md:68 says muse and grok are 'explicit-only and never auto-detected', the same conflated phrasing that sase/repos/plans/202608/muse_documentation_wording.md corrected everywhere else (README.md, INSTALL.md, docs/llms.md, docs/agent_providers.md, docs/configuration.md, docs/xprompt.md, and both blog posts under docs/blog/posts/). That plan's file list did not include docs/getting_started.md, so this occurrence was left stale. Should get the same treatment: state plainly that Muse/Grok are never auto-detected (separate fact from alias-pool routing), without changing provider autodetection or model-alias pool behavior.

## Lineage

```mermaid
flowchart TD
    n0["sase-m3: docs/getting_started.md still uses overloaded 'explicit-only' Muse/Grok wording missed by muse_documentation_wording plan [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ab.2--7][1] | Check candidate duplicate for getting_started provider wording failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ab.2.md

<!-- sase:referenced-by:end -->
