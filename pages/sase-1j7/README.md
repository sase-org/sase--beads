# Bead: sase-1j7 — Attachment discovery uses workspace owner/repo key instead of canonical project identity

[Bead Pages](../README.md) / sase-1j7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.64` · **Size:** medium
**Created:** 2026-10-09 15:42:59 EDT · **Closed:** 2026-12-12 21:48:23 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1da][1] | Both change attachment store discovery; this report concerns canonical project identity rather than honoring the disabled flag. |
| related | [bead:sase-1db][2] | Both touch private attachment store discovery; canonical project identity and remote visibility verification require separate fixes. |
| related | [bead:sase-1xr][3] | Other attachment paths that still take the project from the current directory. |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1da/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1db/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xr/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/bead/attachments/upload/discovery.py::resolve_project_key and _project_key_from_checkout_marker`

From a managed bob-cli workspace on apollo, resolve_project_key(None) returns bobs-org/bob-cli; hidden_clone_path returns None and discover_shared_store(None) returns None. infer_project_name_from_cwd() returns gh_bobs-org__bob-cli, and supplying that canonical project_key discovers the existing private store. The land agent attachment path failed at 2026-10-09T19:15:22Z and after bead sync; athena SSH reading succeeded. The slash in the raw marker key is rejected by hidden_sidecar_clone_dir, then swallowed as no store. The same key shape reproduces for sase-org/sase.

Cold-cache agents cannot retrieve public or private bead attachments despite authorized shared storage. Cached bytes hide the bug. Normalize through canonical project identity for store/outbox lookup, preserve discovery error diagnostics, and add realistic managed-marker cold-cache read plus upload-discovery regression coverage. Respect the Rust shared-backend boundary; do not change attachment privacy policy.

## Notes

[2026-12-13T02:48:23Z · sase-1xe.land] Phase 7, 38f74f2e59: managed workspaces find the registered project's attachment stores

## +1 Evidence

> **+1** by `sase-1ou.5.1.land` · 2026-10-28 14:51:29 EDT
> **Observed since:** 2026-10-28 14:40:36 EDT
>
> Independent landing reproduction for proposed follow-up sase-1ou.5.1.3 note 3 at sase d1a576ab4e: sase bead attachment push sase-1ou.5.1.2 exits 1 with no attachment shared store. resolve_project_key(None) returns sase-org/sase; infer_project_name_from_cwd() returns gh_sase-org__sase. Source discovery returns the raw marker key before canonical inference. The fleet bundle is locally cached (SHA256 70cd3ea90a7f3f9109b2a2ace9db79400a3118048fe4422e95270e742ff13c28) and all 20 fixture tests pass, but successors on another host still cannot rely on cold-cache retrieval. This is corroboration of the existing discovery defect, not proof shared upload succeeded.

## References

- file:explicit:cb9c1273a6b9b1031b52ba02

## Lineage

```mermaid
flowchart TD
    n0["sase-1j7: Attachment discovery uses workspace owner/repo key instead of canonical project identity [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Evaluating bug task beads for ranked fix list | 2 |
| read-by | [agent:research.6j.grk][2] | Need CI-blocking and correctness bug evidence for ranking | 1 |
| read-by | [agent:sase-1ou.5.1.land][3] | Determine whether the unavailable private attachment store duplicates canonical workspace discovery bug | 1 |
| read-by | [agent:sase-1xe.7][4] | Bug fixed by my phase | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.5.1.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.7/README.md

<!-- sase:referenced-by:end -->
