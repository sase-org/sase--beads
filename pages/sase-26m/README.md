# Bead: sase-26m — sase doctor's publication digest check fails for a project without an agents sidecar and for the renamed fleet project

[Bead Pages](../README.md) / sase-26m

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-262.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-262.1.land/README.md) · **Size:** large
**Created:** 2026-12-28 04:20:11 EST

## Description

Proposed by phase `sase-262.1.9` (note 1) and confirmed while landing epic `sase-262.1`. The epic did not cause it.

`sase doctor -C state.agent_publication_digest` is an ERROR on athena: "2 project(s) could not be checked for digest drift". There are two separate causes.

1. **sase-bob: "agents sidecar is disabled or unavailable".** The project has no sidecar clones at all, so there is nothing to check. `resolve_sync_targets` returns this as a `skip_reason`, but `checks_agent_publication_digest.py` puts `outcome.error or outcome.skip_reason` in one list of errors. A project that is skipped on purpose should not make the check fail.
2. **fleet: "owner manifest project identity does not match".** `read_owner_manifest` (`agents_sync/v2_manifest_io.py`) refuses the manifest because it names another project. The project was probably renamed from `tailnet` to `fleet` around December 24 (`~/.sase/projects/tailnet-to-fleet-20261224` exists), and its manifest would then still carry the old identity. I did not prove this. If it is right, publishing agents for fleet is broken too, not just this check.

**Next steps.** Count skips apart from errors. Then compare the manifest's project with the current identity, find out whether fleet can still publish, and decide how a rename should move the manifest.

---

\## Bug

- **Location:** `src/sase/doctor/checks_agent_publication_digest.py and src/sase/agents_sync/v2_manifest_io.py:read_owner_manifest`

Run sase doctor -C state.agent_publication_digest -v on athena.

## Lineage

```mermaid
flowchart TD
    n0["sase-26m: sase doctor's publication digest check fails for a project without an agents sidecar and for the renamed fleet project [open]"]
```
