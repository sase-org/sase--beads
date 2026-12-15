# Bead: sase-k9 — Provider-declared Referenced By columns need a spec-wire column vocabulary

[Bead Pages](../README.md) / sase-k9

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-js.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-js.land.md) · **Size:** large
**Created:** 2026-08-12 12:00:43 EDT · **Closed:** 2026-08-12 13:57:21 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ka][1] | both are sase-js.6 follow-ups on the Referenced By write-back / publication subsystem; sase-k9 adds a provider column vocabulary to the spec wire while this task publishes ref-uses.json through the v2 payload contract. Worth checking for... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ka/README.md

<!-- sase:links:end -->

## Description

Add provider-declared Referenced By columns; the epic's §3.8 wants columns from the provider spec, but the spec wire has no column vocabulary yet, so this needs a wire change plus a coordinated sase-research release. Proposed by sase-js.6 (Reference links and Referenced By write-back) during landing of epic sase-js (Artifact reference contract).

## Lineage

```mermaid
flowchart TD
    n0["sase-k9: Provider-declared Referenced By columns need a spec-wire column vocabulary [closed]"]
```
