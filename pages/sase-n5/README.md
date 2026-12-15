# Bead: sase-n5 — test\_panel\_mixed\_bucket\_sections\_title\_and\_restore fails under the full parallel lane, passes in isolation

[Bead Pages](../README.md) / sase-n5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.03b--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.03b.md) · **Size:** large
**Created:** 2026-08-16 10:37:45 EDT · **Closed:** 2026-08-24 13:29:57 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | retired umbrella for ACE TUI tests that fail under the full parallel run and pass in isolation. Its close reason forbids +1/reopen and routes this shape to a node-specific task, which is why sase-n5 exists. |
| related | [bead:sase-j7][2] | in-progress epic fixing the sase-ct flake class at its root (process-global state leaking between tests). This node is the same class; sase-j7.2's leak detector is the natural instrument if host config/launch-setting rows are shifting re... |
| related | [bead:sase-mv][3] | same check-full run's gw8 config-cache cascade leaked the host athena overlay (llm_provider.default_model, id.machine_name). If that leak can also change Models panel row order, sase-n5 may be a sibling symptom rather than a distinct hig... |
| related | [bead:sase-oh][4] | another Models-panel full-lane flake (test_panel_mixed_bucket_sections_title_and_restore). Different node and assertion; do not merge without a shared traceback. |
| related | [bead:sase-ol][5] | sibling node-specific 'passes in isolation, fails under the full parallel lane' tasks. This one differs in kind: it is a render-convergence race in a PNG snapshot's settle path rather than process-global state leaking between tests, so i... |
| related | [bead:sase-si][6] | Both are Models-panel full-parallel/pass-isolation flakes; this task covers a different runner-limit node and assertion. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-mv/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-oh/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ol/README.md
[6]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-si/README.md

<!-- sase:links:end -->

## Description

tests/test_models_panel_bucket_navigation.py::test_panel_mixed_bucket_sections_title_and_restore failed on worker gw10 during monitored just check-full xbfsm7s2nb5e (2026-08-16, tree 30c9ba23b plus uncommitted proc_ownership_closeout remediations that do not touch the Models panel). After drilling into bucket:worker with 'l' and restoring with 'h', the highlighted row was launch:default_model instead of bucket:worker.

Isolation: the exact node passed in 0.43s as part of a 5/5 -p no:randomly bundle immediately after the full-lane failure. This is the sase-ct class (ACE TUI red under the full parallel lane, green alone). Retired umbrella sase-ct forbids +1/reopen, so this is a node-specific task.

Scope: find whether restore after _refresh_rows loses the bucket highlight because of row-order/process-global config leakage (launch setting rows shifting) or a race in ModelsPanel highlight restore; isolate the panel from leaked host config if needed; re-measure with just test-contention on this node and tests/reproducible_flake_baseline.txt. Do not treat just test-visual PNG chrome as this defect.

Not caused by proc_ownership_closeout (no Models panel edits).

## Notes

[2026-08-16T14:38:16Z · 03b--1] RELATED: sase-ct — retired umbrella for ACE TUI tests that fail under the full parallel run and pass in isolation. Its close reason forbids +1/reopen and routes this shape to a node-specific task, which is why sase-n5 exists.

[2026-08-16T14:38:40Z · 03b--1] RELATED: sase-j7 — in-progress epic fixing the sase-ct flake class at its root (process-global state leaking between tests). This node is the same class; sase-j7.2's leak detector is the natural instrument if host config/launch-setting rows are shifting restore.

[2026-08-16T14:39:21Z · 03b--1] RELATED: sase-mv — same check-full run's gw8 config-cache cascade leaked the host athena overlay (llm_provider.default_model, id.machine_name). If that leak can also change Models panel row order, sase-n5 may be a sibling symptom rather than a distinct highlight-restore bug.

[2026-08-25T22:01:02Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ct

[2026-08-25T22:01:04Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j7

[2026-08-25T22:01:05Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-mv

## References

- file:explicit:c336e6b753af7be80078a3ea

## Lineage

```mermaid
flowchart TD
    n0["sase-n5: test_panel_mixed_bucket_sections_title_and_restore fails under the full parallel lane, passes in isolation [closed]"]
```
