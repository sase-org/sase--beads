# Bead: sase-ka — Publish agents/\<agent\>/ref-uses.json through the v2 publication payload contract

[Bead Pages](../README.md) / sase-ka

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-js.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-js.land.md) · **Size:** large
**Created:** 2026-08-12 12:03:13 EDT · **Closed:** 2026-08-12 13:57:21 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-k9][1] | both are sase-js.6 follow-ups on the Referenced By write-back / publication subsystem; sase-k9 adds a provider column vocabulary to the spec wire while this task publishes ref-uses.json through the v2 payload contract. Worth checking for... |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-k9/README.md

<!-- sase:links:end -->

## Description

Publish agents/<agent>/ref-uses.json through the v2 publication payload contract; today the manifest is read locally and staged into referenced-by outbox rows. Proposed by sase-js.6 (Reference links and Referenced By write-back) during landing of epic sase-js (Artifact reference contract).

## Notes

[2026-08-12T16:05:26Z · sase-js.land] RELATED: sase-k9 — both are sase-js.6 follow-ups on the Referenced By write-back / publication subsystem; sase-k9 adds a provider column vocabulary to the spec wire while this task publishes ref-uses.json through the v2 payload contract. Worth checking for shared publication-pipeline changes before implementation.

[2026-08-25T21:59:32Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-k9

## Lineage

```mermaid
flowchart TD
    n0["sase-ka: Publish agents/&lt;agent&gt;/ref-uses.json through the v2 publication payload contract [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ex.7--1][1] | check if publication_payload belongs to sase-ka | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ex.7.md

<!-- sase:referenced-by:end -->
