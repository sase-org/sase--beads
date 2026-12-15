# Bead: sase-1gx — Read-only bead paths auto-initialize stores and attempt SDD-init commits

[Bead Pages](../README.md) / sase-1gx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0x3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0x3.md) · **Size:** medium
**Created:** 2026-10-05 18:17:13 EDT · **Closed:** 2026-10-08 10:39:32 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/close_top_ten_impact_task_beads.md][1] | Rank 5. Read-only bead resolution never initializes or commits. |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/close_top_ten_impact_task_beads.md

<!-- sase:links:end -->

## Description

Read-only bead lookups still auto-initialize the bead store and attempt SDD-init commits in whatever repo the cwd resolves to, even for display-only lookups.

Chain: get_read_view() -> get_project() -> init_beads() in src/sase/bead/cli_common.py; init_beads() calls ensure_bare_git_sdd_initialized(root, commit=True, push=False) for BEADS_DIRNAME stores. The attachment doctor (inspect_attachment_health) and plan-archive doctor reach it through get_read_view, so display-only paths can write/commit generated SDD scaffolding into the resolved checkout. The stray-root-sdd plan (202610/remove_stray_root_sdd_dir.md) isolated the four known leaky tests and hardened is_local_bare_git_workspace, but the read path itself still mutates.

Desired: read-only resolution never initializes or commits; it should open the existing store or report unavailable.

---

\## Bug

- **Location:** `src/sase/bead/cli_common.py:get_read_view/get_project/init_beads`

Call get_read_view() with cwd resolving to a checkout without a bead store; init_beads() runs ensure_bare_git_sdd_initialized(commit=True).

Display-only lookups can write and commit generated SDD scaffolding into an unrelated checkout.

## Notes

[2026-10-08T14:39:32Z · sase-1i5.3] Phase sase-1i5.3 readonly-bead-store: get_read_view() in src/sase/bead/cli_common.py now opens an existing usable store or raises typed BeadStoreUnavailableError (src/sase/bead/cli_location.py) naming cwd and searched locations; never calls init_beads/ensure_bare_git_sdd_initialized/commit_sdd_files. Materializes already-configured sidecar clones for reads but never inits. CLI reads (list/search/ready/blocked/stats/dep list+tree/ref list/history) print Error and exit 1; doctor returns empty report, artifact create wraps as unavailable, agent display returns None, plan_show returns None via ValueError. No caller mutates via read view (verified by grep). Verified: 7 new no-write regression tests in tests/test_bead/test_readonly_bead_store.py pass; 28 tests in test_cli_resolution + readonly pass; 61 tests across resolution/history/agent-display/artifact-link pass; sase tool run check lint stages pass with no NEW failures (full test stage still running, run 32edf92a).

[2026-10-08T15:28:56Z · sase-1i5.3] readonly-bead-store (sase-1i5.3) landed the real fix: get_read_view opens an existing usable store incl. materializing configured sidecars, else raises BeadStoreUnavailableError (a SddMaterializationError; CLI prints one line + exit 1); never init/commit. Evidence: 8 no-write regression tests pass (tests/test_bead/test_cli_read_only_store.py), full tests/test_bead 2704 passed with 1 pre-existing base failure, base-vs-fixed probe shows sdd/ created before and untouched after.

## Lineage

```mermaid
flowchart TD
    n0["sase-1gx: Read-only bead paths auto-initialize stores and attempt SDD-init commits [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3y.cdx][1] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][2] | Audit of task beads created in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.grk][3] | Audit recently created task beads for 48h impact ranking | 1 |
| read-by | [agent:sase-1i5.3][4] | verify owned bead state | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1i5.3/README.md

<!-- sase:referenced-by:end -->
