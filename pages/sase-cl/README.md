# Bead: sase-cl — Fix SASE commit publication scan hang

[Bead Pages](../README.md) / sase-cl

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +4 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.qg.f0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.qg.f0.md)
**Created:** 2026-07-31 13:19:31 EDT · **Closed:** 2026-08-03 10:41:05 EDT

## Previously Closed

> ↺ Closed 2026-08-01T11:51:13Z · canceled
>
> I'm pretty sure we already fixed this.
>
> Reopened 2026-08-02T16:14:24Z by a +1 from @s6

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-mh][1] | earlier commit-publication hang after a successful push was fixed around dismissed_bundles/agent-registry scanning; this recurrence has the same finalizer impact but a different observed stack in agent-hood neighbor rendering. |
| related | [bead:sase-wy][2] | sase-cl fixed the same unbounded registry staleness scan on the display/publication path (scanfix); sase-wy is the reservation path, which intentionally still pays the full proof and rebuilds under the global name lock |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-mh/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-wy/README.md

<!-- sase:links:end -->

## Description

During finalizer commit for glyph-only compact bead rows, sase_git_commit created and pushed commit 7d4afb394 successfully, then hung for several minutes in post-commit publication. py-spy showed the hot path: run_agent_publication_step -> refresh_committed_plan_header -> build_plan_association_index -> resolve_agent_association_url -> get_reserved_family_names -> registry_file_is_stale -> source_signature_paths -> dismissed_bundles.rglob("*.json"). The process stayed CPU-bound until interrupted; git status was clean and origin/master contained the commit. Investigate caching or bounding dismissed_bundles scanning in agent name registry publication.

## Notes

[2026-08-01T11:17:05Z · qv] Revalidated during open task-bead audit on master d462e97bb. The standard 27-worker just test run spent 124.00s in tests/test_dismissed_bundle_persistence.py::test_save_dismissed_bundle_is_fast_with_many_existing_bundles, matching the recursive dismissed_bundles scan reported in this task and confirming this remains a post-c82eff9a0 recurrence rather than a duplicate of closed sase-c7.

[2026-08-03T14:41:05Z · sase-ej.6] Verified by file:explicit:d810d5c2d2adbad190d77e03: final timed commit 465676c69 completed in 10.190s with 17,279 dismissed-bundle JSON files; py-spy saw no legacy run_agent_publication_step frame and no refresh_committed_plan_header/publish_committed_agent_hood/publish_prompt_archive frames, only queue_sidecar_publication_step writing typed outbox requests. sidecar_publication drained agent_hood, bead_pages, and plan_header (1 each), and doctor reported 0 queued publication requests. Registry lookup was already bounded by the earlier scanfix phases; this phase verified publication is no longer on the commit path.

[2026-08-05T21:35:49Z · sase-fa.5] Recorded for epic sase-fa's land phase (sase-fa.5): epic sase-ej's async sidecar-publication chop/queue design (credited in the note above) has since been reverted by sase-fa because it left SASE_AGENT commit footers dangling. This bead stays closed and does not reopen from that revert: the earlier sase-ej.6 verification note already identified that 'registry lookup was already bounded by the earlier scanfix phases' (sase-ej.1, perf: bound agent registry scans during association builds, c6bed8236) — it is scanfix, not the sidecar_publication chop, that fixed the multi-minute commit hang this bead reported, and sase-fa deliberately keeps scanfix while reverting everything else. A future reader should not conclude the sase-fa revert reopens this bead.

## +1 Evidence

> **+1** by `s6` · 2026-08-02 12:14:24 EDT
>
> Independent reproduction during post-completion finalizer for commit a39ca1f9d: sase_git_commit printed create_commit completed successfully and skipped prompt archive publication because raw_xprompt.md was unavailable, then stayed CPU-bound for several minutes in post-commit publication. py-spy showed run_agent_publication_step -> refresh_committed_plan_header -> build_plan_association_index -> resolve_agent_association_url -> get_reserved_family_names -> registry_file_is_stale -> source_signature_paths -> dismissed_bundles.rglob('*.json'); Ctrl-C produced the same traceback at dismissed_bundles.rglob. git status was clean and origin/master contained a39ca1f9d after interruption.

> **+1** by `s5` · 2026-08-02 13:14:37 EDT
>
> Independent reproduction during post-completion finalizer for commit fa43d2f46: sase_git_commit printed create_commit completed successfully and pushed the commit to origin/master, then stayed CPU-bound for over four minutes in post-commit publication. py-spy showed run_agent_publication_step -> refresh_committed_plan_header -> build_plan_association_index -> resolve_agent_association_url -> get_reserved_family_names -> registry_file_is_stale -> source_signature_paths -> iter_agent_artifact_dirs; Ctrl-C traceback ended in iter_agent_artifact_dirs. git status was clean and origin/master contained fa43d2f46 after interruption.

> **+1** by `se` · 2026-08-02 16:32:17 EDT
>
> Independent reproduction during post-completion finalizer for commit 4fcaee95a5e543fd6635fc820e64b3cd2776480d: sase_git_commit printed create_commit completed successfully and pushed HEAD to origin/master, then stayed CPU-bound in post-commit publication. Ctrl-C traceback showed run_agent_publication_step -> refresh_committed_plan_header -> build_plan_association_index -> get_reserved_family_names -> registry_file_is_stale. A bounded 'sase_git_commit --resume' replay reproduced the same stall in plan-header publication; git status remained clean and HEAD matched origin/master.
>
> **References:** file:explicit:da61b659333d5ebd64bb19db

> **+1** by `sl` · 2026-08-03 08:14:35 EDT
>
> Independent reproduction during post-completion finalizer for commit e257d6b1b: sase_git_commit printed create_commit completed successfully, skipped prompt archive publication because raw_xprompt.md was unavailable, and pushed HEAD to origin/master, then remained CPU-bound for over five minutes in post-commit tracking/publication. Ctrl-C traceback showed run_agent_publication_step -> refresh_committed_plan_header -> build_plan_association_index -> resolve_agent_association_url -> get_reserved_family_names -> registry_file_is_stale -> _source_signature -> path.stat. git status was clean and HEAD matched origin/master after interruption.

## References

- file:explicit:da61b659333d5ebd64bb19db

## Lineage

```mermaid
flowchart TD
    n0["sase-cl: Fix SASE commit publication scan hang [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1kx.3][1] | Check the related commit-publication hang task cited by the prior task | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1kx.3/README.md

<!-- sase:referenced-by:end -->
