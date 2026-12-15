# Bead: sase-1da — Attachment store discovery ignores repos.sidecar.builtin.attachments-private.disabled once the hidden clone exists

[Bead Pages](../README.md) / sase-1da

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ck.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ck.land/README.md) · **Size:** medium
**Created:** 2026-09-30 08:19:20 EDT · **Closed:** 2026-09-30 16:50:40 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ck][1] | Defect from the bead note attachments epic; found during its landing |
| related | [bead:sase-1d5.4][2] | sase-1d5.4 rewrites discover_stores and hidden_clone_path per role; honor the disabled flag in that new per-role discovery |
| related | [bead:sase-1j7][3] | Both change attachment store discovery; this report concerns canonical project identity rather than honoring the disabled flag. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ck/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1d5/sase-1d5.4.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1j7/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/bead/attachments/upload/discovery.py::discover_shared_store`

Root cause: `discover_shared_store()` in `src/sase/bead/attachments/upload/discovery.py` (and the doctor's `_clone_for_key()` in `src/sase/doctor/checks_attachment_store.py`) returns a `GitAttachmentStore` whenever the hidden bare clone `~/.sase/projects/<key>/repos/attachments-private` exists and has an `origin` remote. Neither consults the merged sidecar config, so `repos.sidecar.builtin.attachments-private.disabled: true` is ignored once a clone exists.

Repro (code read, sase master 63bde575f0): with an existing hidden clone that has a remote, set `repos.sidecar.builtin.attachments-private.disabled: true` in project config, then `sase bead note <id> "see @./file.txt"`: the write echo reports the private store destination and the bytes upload through the existing clone instead of staying local.

Found by the docs refresh agent in commit 28efa6f84c ("Suspected code issues: attachment upload discovery ignores a disabled sidecar when its clone remains"), which rewrote docs/beads.md and docs/init.md to document the current behavior; re-verified by the sase-1ck (bead note attachments) land agent. The epic originally documented that `disabled: true` keeps objects local.

Fix: resolve the project's merged sidecar entries (e.g. `configured_sidecar_roles(..., include_hidden=True)` or `merged_sidecar_entries_from_config`) for the resolved project key and treat a disabled attachments-private role as no store in discovery and the doctor check; then restore the docs promise. Coordinate with sase-1d5.4, which rewrites `discover_stores` per role (`hidden_clone_path(project_key, role)`); land after it to avoid colliding with that phase's salvaged diff.


A user who disables the private attachments sidecar after a clone was created (for example to stop attachment bytes leaving the machine) still uploads every new attachment. Workaround: pass `-L/--local-only` per attachment or delete the hidden clone.

## Notes

[2026-09-30T20:50:40Z · sase-1d5.land] Fixed by epic sase-1d5 (public_store phase sase-1d5.4, commit 80f64cc20b): discover_shared_store / discover_shared_store_with_meta / discover_public_store in src/sase/bead/attachments/upload/discovery.py now return no store when the role's merged sidecar entry has disabled: true (role_disabled via merged_sidecar_entries_from_config), and the doctor's _clone_for_key in src/sase/doctor/checks_attachment_store.py does the same. docs/beads.md and docs/init.md (sase-1d5.8) restored the promise that disabling hides the role even when a clone exists. The sase-1d5 landing adds test_disabled_private_role_hidden_even_with_clone (a planted attachments-private clone is discovered, then hidden once disabled) and strengthens the public-role test with the same positive control; both pass.

## Lineage

```mermaid
flowchart TD
    n0["sase-1da: Attachment store discovery ignores repos.sidecar.builtin.attachments-private.disabled once the hidden clone exists [closed]"]
```

## Dependencies

- **Depends on:** [sase-1d5](../sase-1d5/README.md) ✓ · ⧖ 2026-09-30

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:64][1] | Distinguish adjacent private-store bugs from the workspace marker mismatch | 1 |
| read-by | [agent:sase-1d5.land][2] | Beads blocked by epic sase-1d5; check whether landing resolves them | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.64/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1d5.land/README.md

<!-- sase:referenced-by:end -->
