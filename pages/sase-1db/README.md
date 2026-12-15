# Bead: sase-1db — attachments-private store never verifies an existing remote is private before pushing attachment bytes

[Bead Pages](../README.md) / sase-1db

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ck.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ck.land/README.md) · **Size:** medium
**Created:** 2026-09-30 08:19:37 EDT · **Closed:** 2026-11-12 19:17:26 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ck][1] | Hardening gap from the bead note attachments epic; found during its landing |
| related | [bead:sase-1d5.4][2] | sase-1d5 adds the anonymous remote_visibility probe this check should reuse for the attachments-private remote |
| related | [bead:sase-1j7][3] | Both touch private attachment store discovery; canonical project identity and remote visibility verification require separate fixes. |

_Plus 10 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ck/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1d5/sase-1d5.4.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1j7/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/sdd/_sidecar_init.py::preflight_sidecars`

Root cause: `sase repo init` sidecar preflight (`preflight_sidecars` in `src/sase/sdd/_sidecar_init.py`) compares visibility only when the provider reports `status == "not_found"`, i.e. when it would *create* a missing attachments-private remote. When the remote already exists (or the hidden bare clone points at a pre-existing repo), nothing checks that the remote is actually private before `GitAttachmentStore` pushes attachment bytes to it. `describe_label()` in `src/sase/bead/attachments/upload/discovery.py` unconditionally labels the store "(private)".

Repro (code read, sase master 63bde575f0): point `repos.sidecar.builtin.attachments-private` at an existing public repository (or make the created repo public on GitHub afterwards), run `sase repo init`, then attach a file: the preflight passes, the echo says "→ <owner/repo> (private)", and the bytes are pushed to a public repo.

Found by the docs refresh agent in commit 28efa6f84c ("existing remote visibility is not verified"), which changed docs/init.md and docs/beads.md to tell users to verify an existing remote's visibility themselves; re-verified by the sase-1ck (bead note attachments) land agent. sase-1ck's plan scoped the visibility preflight to creation only.

Fix: once sase-1d5 lands its anonymous remote-visibility probe (`remote_visibility`, sase-1d5.3/1d5.4), run it for the attachments-private remote in repo-init preflight, the `project.attachment_store` doctor check, and before the first upload per process; refuse or warn when it reports `public`, and stop hard-coding the "(private)" label.


Attachment bytes believed private can be published to a public repository without any warning, while the UI labels the destination "(private)". The docs now tell users to verify visibility by hand.

## Notes

[2026-09-30T20:36:53Z · sase-1d5.land] INTEGRATION (sase-1d5.land, 2026-09-30, master 7885562f54): sase-1d5 landed the anonymous probe this fix needs, src/sase/bead/attachments/remote_visibility.py resolve_remote_visibility(url) -> public|private|unknown, with a cache and an injectable prober (set_remote_visibility_prober). The doctor part is already done: e1f10caaf0 (sase-1d5.5) added _private_store_anonymously_readable to src/sase/doctor/checks_attachment_store.py, which reports an error finding when the attachments-private remote is anonymously readable. Still open: (1) sase repo init preflight for an EXISTING attachments-private remote (src/sase/sdd/_sidecar_init.py preflight_sidecars only compares visibility on status == not_found); (2) a once-per-process check before the first private upload; (3) describe_label in src/sase/bead/attachments/upload/discovery.py still hard-codes '(private)' for the private store. The public-store injection guard (probe the beads remote before creating the public role) is a template for (1).

[2026-11-13T00:17:26Z · sase-1sd.land] Fixed by epic sase-1sd phase .7, commit 03b3a01dc9. repo-init preflight probes existing attachments-private remotes with resolve_remote_visibility: public refuses, unknown proceeds. GitStoreWrites.put probes once per clone per process before the first private upload; public raises BlobStoreError and is not cached, so a retry re-probes. describe_label reports (private) / (private, unverified) / (PUBLIC — not private!) from the probe. Covered by tests/test_bead/test_attachment_private_remote_verify.py and tests/sdd_store/test_sidecar_init_preflight.py. The lander verified the source.

## Lineage

```mermaid
flowchart TD
    n0["sase-1db: attachments-private store never verifies an existing remote is private before pushing attachment bytes [closed]"]
```

## Dependencies

- **Depends on:** [sase-1d5](../sase-1d5/README.md) ✓ · ⧖ 2026-09-30

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:64][1] | Distinguish adjacent private-store bugs from the workspace marker mismatch | 1 |
| read-by | [agent:research.3a.cdx][2] | Final status and ownership check for the ranked cdx recommendations | 2 |
| read-by | [agent:research.3a.final][3] | Resolve researcher disagreement on security-bead priority (1ot vs 1db) | 1 |
| read-by | [agent:research.4a.cdx][4] | Final eligibility check for seven independently recommended existing task beads | 3 |
| read-by | [agent:research.4a.final][5] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:research.4a.gem][6] | candidate evaluation for 7 highest impact task beads | 1 |
| read-by | [agent:sase-1d5.land][7] | Beads blocked by epic sase-1d5; check whether landing resolves them | 1 |
| read-by | [agent:sase-1ou.5.1.land][8] | Compare missing shared private attachment storage with existing attachment visibility task | 1 |
| read-by | [agent:sase-1sd.7][9] | need task scope for phase sase-1sd.7 | 1 |
| read-by | [agent:sase-1sd.land][10] | Need task bead status for epic landing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.64/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1d5.land/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.5.1.land/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.7/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md

<!-- sase:referenced-by:end -->
