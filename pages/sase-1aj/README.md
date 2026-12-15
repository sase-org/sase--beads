# Bead: sase-1aj — Bucket alias actions race the models panel snapshot worker

[Bead Pages](../README.md) / sase-1aj

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1aa.land` · **Size:** small
**Created:** 2026-09-26 07:48:59 EDT · **Closed:** 2026-10-26 13:58:27 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | Retired historical TUI-flake umbrella directs future failures to node-specific tasks |
| related | [bead:sase-x2][2] | Same models-panel snapshot-worker race; this task covers a different failing node in bucket actions |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-x2/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-1aa.2 note #2. In tests/test_models_panel_actions.py::test_alias_actions_on_bucket_are_guarded[o], a full parallel run raised OptionDoesNotExist for bucket:research, while the same node passed alone and on the clean base. The test calls highlight_row after only pilot.pause; alias rows are applied asynchronously by the provider-snapshot worker. Add wait_for_snapshot_idle before bucket highlighting and keep the action assertions. This is the same race mechanism documented for neighboring models-panel tests in sase-x1 and sase-x2, but this is a distinct node per the retired sase-ct umbrella policy.

---

\## Flake report

- **Test:** `tests/test_models_panel_actions.py::test_alias_actions_on_bucket_are_guarded[o]`
- **Repro:** `just check (full parallel lane); isolate with .venv/bin/python -m pytest tests/test_models_panel_actions.py::test_alias_actions_on_bucket_are_guarded -q`

One failure in four identical parameters under full parallel load (OptionDoesNotExist bucket:research); the node passed solo on the same tree and clean base. Current isolated rerun passed all four parameters. The test lacks wait_for_snapshot_idle after mount, matching existing x1/x2 race evidence.

## Notes

[2026-10-26T17:58:27Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): DUPLICATE of sase-x1. Same models-panel provider-snapshot race as open sase-x2/sase-x1 (highlight_row before _provider_snapshot_worker settles); test unchanged since 495f10b71e (08-16) and still lacks wait_for_snapshot_idle; one fix in tests/_models_panel_helpers.py (make highlighting await wait_for_snapshot_idle) covers x1/x2/1aj.

## References

- file:explicit:1667171cfac892ef95a76332

## Lineage

```mermaid
flowchart TD
    n0["sase-1aj: Bucket alias actions race the models panel snapshot worker [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ci][1] | Compare the models snapshot-worker race with the current reset-test failure | 1 |
| read-by | [agent:sase-1ou.6.land--3][2] | Verify newer phase evidence and absorbed node aliases before closing dormant flake reports | 1 |
| read-by | [agent:sase-1sb.2.1.land--3][3] | Check whether this models-panel snapshot-worker race already captures the new flaky node. | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1ci/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1sb.2.1.land.md

<!-- sase:referenced-by:end -->
