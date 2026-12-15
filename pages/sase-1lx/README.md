# Bead: sase-1lx — Project label audit rejects the archived-prompt repair storage identity

[Bead Pages](../README.md) / sase-1lx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1lh.7.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.7.land.md) · **Size:** small
**Created:** 2026-10-16 20:16:54 EDT · **Closed:** 2026-10-16 23:04:43 EDT

## Description

PR #299 floor-smoke run 38982644527 has 1 failed / 831 passed; sole failure is repair_archived_prompt_path deriving Path(project_file).parent.name in src/sase/ace/tui/actions/hints/_view_target_repair.py. The result feeds hidden_sidecar_clone_dir(project_key, AGENTS_SIDECAR_ROLE), not a displayed project name. tests/_project_display_presentation_audit_path_labels.py requires every identity derivation to have a deliberate exemption and rationale but this new site was omitted. Reproduces in Master Gate 38983979564 and isolated on f6ff20ef2a. Review all consumers and add the precise identity-only exemption (or route through the established identity helper with corresponding audit entry); retain existing real label-leak guards and logical-plan/archive repair tests. Do not replace the storage key with a human display label. Release integration repair may close this task after verification.

---

\## CI failure

- **Node:** `tests/test_project_display_presentation_audit.py::test_project_labels_never_derive_from_paths`

Static AST audit unconditionally reports the new unallowlisted storage-identity expression; same exact failure in floor smoke, Master Gate, and isolated local pytest.

## Notes

[2026-10-17T03:04:43Z · sase-1lh.7.5.land] Verified while landing sase-1lh.7.5: f564f0f996 adds a narrow, reasoned identity exemption for repair_archived_prompt_path. The source passes Path(project_file).parent.name only to hidden_sidecar_clone_dir; it does not render it. The complete project presentation audit passes within the 118-test landing set at 4cb33feae9.

## +1 Evidence

> **+1** by `sase-1le.20.1.land` · 2026-10-16 21:41:49 EDT
> **Observed since:** 2026-10-16 20:52:54 EDT
>
> Relayed by the sase-1le.20.1 land agent: phase sase-1le.20.1.16--1 (note #2) reproduced test_project_labels_never_derive_from_paths on clean HEAD a9701c36e6 with docs stashed. It is still red on master 021f9f2316 in Master Gate 38988689466 shard 6. sase-1ly reports the same defect.

## References

- file:explicit:7452d1d4b006dacd914725b4

## Lineage

```mermaid
flowchart TD
    n0["sase-1lx: Project label audit rejects the archived-prompt repair storage identity [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1lh.7.5.2][1] | Need existing owner records before adding resolution evidence for launch fakes, identity audit, and image drift | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1lh.7.5.2/README.md

<!-- sase:referenced-by:end -->
