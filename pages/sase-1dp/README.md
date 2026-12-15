# Bead: sase-1dp — Scan agents-sidecar transcripts and prompt files with the core attachment scanner, add GH013 handling, then enable push protection on existing public sidecars

[Bead Pages](../README.md) / sase-1dp

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1d5.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1d5.land/README.md) · **Size:** large
**Created:** 2026-09-30 16:34:57 EDT · **Closed:** 2026-10-27 07:37:20 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1d5][1] | Epic that built the core scanner, GH013 handling, and sdd_secret_scanning for the attachments sidecar only; ga phase sase-1d5.8 proposed this |
| related | [bead:sase-1ot][2] | Source task whose build epic produced the private audit and the owner-approved remediation request |
| related | [bead:sase-1wz][3] | 1dp added the core attachment scanner to agents-sidecar prompt files; this bead covers what that scan misses (source-path sensitivity and unscanned binaries) |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1d5/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ot/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wz/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Reuse the core attachment secret scanner (`attachment_scan_file`, sase-core `note_attachment/scanner.rs`, rules v1: known values, credential patterns, env dumps) in the agents-sidecar transcript and prompt-file publishers before they push to the public `sase--agents` sidecar. When a hit is found, withhold or redact the file instead of publishing it.

After that, give the publishers GH013 / "push declined due to repository rule violations" handling, modeled on the attachment outbox's permanent `blocked` state and its hidden-clone reset in `src/sase/bead/attachments/upload/secret_scan.py`. Then enable GitHub secret scanning and push protection on the existing public sidecars (sase-github's `sdd_secret_scanning` PATCH, or the manual `gh api` command in sase-github `docs/configuration.md`). Without the GH013 handling, push protection could stall transcript publication.

Evidence: the sase-1d5.3 count-only scan found 17 of 21,467 published transcript/object files with scanner hits (12 known-value, 2 credential-pattern, 3 env-dump). Only counts were recorded, never values.


Proposed by sase-1d5.8 (ga phase of epic sase-1d5, PROPOSED FOLLOW-UP #2). The epic scoped the scanner and push protection to the new attachments sidecar only. Human prerequisite 2 of plan:202609/public_bead_attachments.md leaves enabling push protection on the existing sidecars as the user's call, until the publisher can survive GH013.

## Notes

[2026-10-27T11:37:20Z · sase-1oh.land] Built under decision secret_scan = build by child epic sase-1oh.5.1 (closed). Commits on master:
- sase-core 416db289: publication protection policy;
- sase f4591e9106: durable protection state;
- 67edb9677d: transcripts are scanned and withheld before staging;
- 0f76e05de4: prompt archive and objects scanned and withheld;
- cecfbbab2f: every publisher path recovers from GH013 by marking the item permanently blocked, resetting the hidden clone and continuing, without replaying blocked bytes;
- c687d8b6eb: closeout of landing gaps A/B/C/E. Fully withheld hoods no longer abort sync; withheld or unverified requests park without charging quarantine; agents git telemetry drops stdout/stderr previews; privately preserved objects are restored after a GH013 reset.

The core attachment scanner (rules v1) runs on every transcript and prompt file. A hit is withheld and keeps a value-free durable record (path and rule ids) that sase doctor surfaces.

Gates:
- custom-7063d7d4: publisher update, verified;
- custom-85522f5d: secret scanning and push protection enabled and verified on sase-org/sase--agents only; by the owner's choice sase--beads, sase--plans and sase--research stay unchanged;
- custom-57bc7a62: the owner approved credential rotation plus history purge for the 27 historical hits.

The private audit (aggregates only) covered tip 5066d26a with rules v1: 138525 files, 27 hits, report audit-report.md (sha256:53a69059...) on sase-1oh.5. The approved remediation is now owned by new task sase-1ot.

sase-1oh.land re-verified at integrated master c687d8b6eb: 94 tests passed across publication protection, transcript and prompt-archive protection, deferred prompt archive, drain accounting, publication recovery (classification, push paths, recovery), doctor publication checks, commit publication, snapshots and sdd git streaming.

## Lineage

```mermaid
flowchart TD
    n0["sase-1dp: Scan agents-sidecar transcripts and prompt files with the core attachment scanner, add GH013 handling, then enable push protection on existing public sidecars [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1oh.5.1.1][1] | Need original task acceptance context for the approved secret scan build | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1oh.5.1.1/README.md

<!-- sase:referenced-by:end -->
