# Bead: sase-1pi — Unblock E2 again: a green macOS core, core cuts the steward really dispatches, and a cutover wait that tracks master

[Bead Pages](../README.md) / sase-1pi

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.15m](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.15m.md) · **Assignee:** `sase-1pi.land`
**Created:** 2026-10-28 20:07:12 EDT
**Plan:** [202610/unblock\_e2\_core\_release\_flow.md](https://github.com/sase-org/sase--plans/blob/main/202610/unblock_e2_core_release_flow.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/unblock_e2_core_release_flow.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/unblock_e2_core_release_flow.md

<!-- sase:links:end -->

## Description

sase-core master CI is green on macOS again, so the daily cut can merge and publish a core. The release steward counts only merge-capable release-plz runs as core cuts, so its CORE_LAG action proposes a real cut and a heal run never hides a failed cut. sase-1oe.4 waits on the core pin that origin/master names now, not on a frozen workspace pin, so it can rehearse and raise the E2 handover gate.

## Notes

[2026-10-29T08:57:01Z · sase-1pj.1.1.land] DISCOVERED ISSUE: tests/test_contract_manifest.py::test_contract_manifest_matches_marker_selection fails deterministically on sase master cc32e69dbb (two reruns, 2026-10-29). The contract marker now selects tests/test_ratchet_core_window_tool_ref.py, which 528d5fe576 (sase-1pi.3, 'check core pins named by a git ref') added with pytestmark = pytest.mark.contract, but tests/contract_manifest.txt was not refreshed. Fix: run just refresh-contract-manifest and check the contract budget. Relayed by sase-1pj.1.1.land from sase-1pj.1.1.5 note #2, which mislabeled it FLAKY.

[2026-10-29T10:49:23Z · sase-1pm.5.1.land] DISCOVERED ISSUE: Landing audit of sase-1pm.5.1 corroborates existing note #1 from current master aef552480b: tests/test_ratchet_core_window_tool_ref.py still declares pytestmark = pytest.mark.contract, while tests/contract_manifest.txt has no entry for this file. This is the manifest failure proposed by sase-1pm.5.1.3 note #2 and sase-1pm.5.1.4 note #2, mistakenly described there as only FLAKY. Causal change remains phase sase-1pi.3 / 528d5fe576. Routed here through sase_new_task instead of creating a duplicate or reopening unrelated historical manifest tasks; refresh the manifest and check its budget as part of this epic.

[2026-10-29T14:32:09Z · sase-1pm.land] Supplementary: sase-1pm.1 note #1 proposed the same contract-manifest failure (relayed by sase-1pm.land, no new task). Still failing at master cddea47cc6; a second missing entry, tests/test_core_finalizer_handoff.py from sase-1pj.2.1.1, is now noted on sase-1pj.2.1.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1pi.1](sase-1pi.1.md) | sase-core master CI passes on macOS, and a core containing the fix publishes | ◐ in_progress | medium | 2026-10-28 | 1 | 1 |
| [sase-1pi.2](sase-1pi.2.md) | Only merge-capable release-plz runs count as core cuts for the steward | ✓ closed | medium | 2026-10-28 | 1 | 2 |
| [sase-1pi.3](sase-1pi.3.md) | The cutover wait follows origin/master's current pin | ✓ closed | small | 2026-10-28 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1pi: Unblock E2 again: a green macOS core, core cuts the steward really dispatches, and a cutover wait that tracks master [in_progress]"]
    n1["sase-1pi.1: sase-core master CI passes on macOS, and a core containing the fix publishes [in_progress]"]
    n2["sase-1pi.2: Only merge-capable release-plz runs count as core cuts for the steward [closed]"]
    n3["sase-1pi.3: The cutover wait follows origin/master's current pin [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1pi.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pi.1/README.md) | [sase-1pi.1](sase-1pi.1.md) | 1 |
| [bbugyi200.athena.sase-1pi.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pi.2/README.md) | [sase-1pi.2](sase-1pi.2.md) | 2 |
| [bbugyi200.athena.sase-1pi.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pi.3/README.md) | [sase-1pi.3](sase-1pi.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@0fd85e4`](https://github.com/sase-org/sase-core/commit/0fd85e4ab6e61ab0aec9be6b85cdb0026e71816c) | fix(tool-run): enforce SQLite wall-clock busy deadlines | [sase-1pi.1](sase-1pi.1.md) | 2026-10-28 20:58:20 EDT |
| sase-core | [`sase-core@95dc0c1`](https://github.com/sase-org/sase-core/commit/95dc0c10db564ad31bc7e63761dd4a6fab4f40e3) | feat(release-steward): bound core-cut dispatches to one per UTC day with merge authority | [sase-1pi.2](sase-1pi.2.md) | 2026-10-28 21:30:14 EDT |
| sase | [`528d5fe`](https://github.com/sase-org/sase/commit/528d5fe576f52c2398156c82e71fde69ceb04bf6) | feat(tools): check core pins named by a git ref | [sase-1pi.3](sase-1pi.3.md) | 2026-10-28 21:30:57 EDT |
| sase | [`35b00c9`](https://github.com/sase-org/sase/commit/35b00c9dad710ecafb903c98defb7c39a4058048) | feat(release-steward): count only merge-capable release-plz runs as core cuts | [sase-1pi.2](sase-1pi.2.md) | 2026-10-28 21:36:37 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.5g.final][1] | Check whether the in-progress core release epic owns the cache-race flake before filing a task | 1 |
| read-by | [agent:research.5g.grk][2] | Characterize recurring sase-core CI failures, flake catalog, and current master-red work | 1 |
| read-by | [agent:sase-1pi.3][3] | Need parent epic DECISIONS and remaining phases | 1 |
| read-by | [agent:sase-1pj.2.1.land][4] | Check whether the sibling contract-manifest drift is tracked by an active epic | 2 |
| read-by | [agent:sase-1pm.5.1.land--5][5] | Confirm the two follow-up dispositions recorded on the completed child epic | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5g.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5g.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pi.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pj.2.1.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pm.5.1.land.md

<!-- sase:referenced-by:end -->
