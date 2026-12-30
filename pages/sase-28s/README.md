# Bead: sase-28s — sase artifact link add reports failure for a link it stored, when one end cannot be updated

[Bead Pages](../README.md) / sase-28s

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.fleet-4p--3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.fleet-4p.md) · **Size:** medium
**Created:** 2026-12-29 23:30:58 EST

## Description

Root cause: `_add_artifact_link_event` in `src/sase/artifact_cli/link_ops.py` raises "artifact-link event was not durable" whenever the publish report has `published != 1`. A parked event is not counted as published, and its reasons are in `parked_operations`, not in `skip_diagnostics`. So the user gets the generic text even though the event was stored. `remove_artifact_link` has the same check.

Found in fleet on 2026-12-30 while linking fleet-4o to tailnet-40. That endpoint was classed `absent` because of the prefix bug in bob-cli-16t. By the code, an endpoint in another project (`foreign`) should fail the same way, but I did not test that.

Wanted: when the event is stored but parked, exit 0, say the link was saved, and name the endpoint that could not be updated and why. Keep the error for events that really were not stored.

`add` also does not put the parked event in the parked ledger or the queue (checked on apollo: neither holds it), so nothing updates the other bead later, even once the endpoint resolves. It should be recorded there so the daily recheck can finish it.

---

\## Bug

- **Location:** `src/sase/artifact_cli/link_ops.py _add_artifact_link_event and remove_artifact_link`

In fleet, run 'sase artifact link add bead:fleet-4o related bead:<an unlinked tailnet-* bead> "test"'. It prints 'artifact-link event was not durable' and exits 1. Run it again: it prints 'unchanged' and exits 0.

Agents think the link was refused, and the other bead's shared record never gets it.

## Lineage

```mermaid
flowchart TD
    n0["sase-28s: sase artifact link add reports failure for a link it stored, when one end cannot be updated [open]"]
```
