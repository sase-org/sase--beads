# Bead: sase-24m — A gate created after midnight releases its workspace without checking the creator's other repositories

[Bead Pages](../README.md) / sase-24m

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-249.1.3.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.land/README.md) · **Size:** small
**Created:** 2026-12-24 13:18:23 EST

## Description

Found by phase sase-249.1.3.1.2 (note 2) and confirmed in the source and on athena while landing epic sase-249.1.3.1.

When a gate ends, SASE checks the repositories its creator had opened for unsaved work before it releases the workspace. `_gate_evidence_artifacts_dir` looks for the creator next to the gate, in the gate's own day directory. Turns are stored by the day they started, so a creator that started the day before is not found.

**Root cause:** `str(Path(artifacts_dir).parent / parent_timestamp)` assumes that both turns started on the same day.

**Suggested fix:** use `resolve_agent_artifact_timestamp_path`, as `_gate_creator_dir` in `src/sase/agent/bead_stop/preserve.py` already does. Add a test with a gate that is created after midnight.

---

\## Bug

- **Location:** `src/sase/gate_turn/start_claim.py:_gate_evidence_artifacts_dir
`

Of 252 gates of the sase projects on athena in December 2026 that name a parent, 17 have it in another day directory, for example gate 20261224035529 with parent 20261223191634.


Only the main checkout is checked for such a gate. Unsaved work in a linked or sidecar repository is not noticed before the workspace goes to another agent.

## Lineage

```mermaid
flowchart TD
    n0["sase-24m: A gate created after midnight releases its workspace without checking the creator's other repositories [open]"]
```
