# Bead: sase-gm — sase/memory/build\_and\_run.md still claims the diff-scoped lane "takes no suite-gate lease"

[Bead Pages](../README.md) / sase-gm

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-gj.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gj.land/README.md) · **Assignee:** `sase-gm` · **Size:** xsmall
**Created:** 2026-08-06 18:49:50 EDT · **Closed:** 2026-08-07 11:17:44 EDT

## Description

Found by the sase-gj land agent. Caused by sase-gj.3 (the middle gear), which made the claim false and did not update the always-loaded memory.

Before sase-gj.3, `just check`'s scoped test lane was serial and took no suite-gate lease at all. The middle gear changed that: when RULE_SERIAL_BUDGET_EXCEEDED is the only reason a selection would escalate, tests/_test_selection_gear.engage_scoped_gear() builds a real `WorkerTokenLease` against `gate_directory()` and calls `try_acquire()`, then runs the selection at the granted width. The lease is bounded (ceiling 4) and strictly non-blocking — a refused grant escalates rather than queues — so the promise that actually matters to agents ("never waits behind another agent's run") still holds, but "takes no suite-gate lease" is now false whenever the gear engages.

STALE IN (both lines carry it):
  sase/memory/build_and_run.md:13  — `just check` comment block: "test lane that takes no suite-gate lease"
  sase/memory/build_and_run.md:27  — "...static import-graph closure and takes no suite-gate lease."

Those propagate verbatim into the generated provider shims AGENTS.md, CLAUDE.md, GEMINI.md, OPENCODE.md, and QWEN.md (lines 20 and 34 of each), so every agent in this repo currently reads the false claim in its always-loaded Tier 1 memory.

ALREADY FIXED, for reference on the wording to match:
  docs/development.md:60 — "The scoped run is serial (`-n 1`) unless the middle gear below wins it a small lease, and it never queues behind other agents' runs either way." (sase-gj.7)
  Justfile — the `test-scoped` and `check` recipe comments, corrected by the sase-gj land agent.

Scope: correct both lines in sase/memory/build_and_run.md, then run `sase memory init` to regenerate AGENTS.md and the provider shims. NOTE FOR THE ASSIGNEE: editing sase/memory/*.md requires the user's explicit permission in the conversation that does the work — per CLAUDE.md, authorization recorded in a bead description does not count. The land agent left this as a task for exactly that reason rather than editing memory without permission. Once the user asks for the edit, running `sase memory init` afterwards is mandatory and needs no separate approval.

## Notes

[2026-08-07T15:17:44Z · sase-gm] Corrected the two stale 'takes no suite-gate lease' claims in sase/memory/build_and_run.md (lines 13 and 27) to match docs/development.md's accurate wording: the scoped test lane is serial unless a middle gear wins it a small, bounded lease, and it never queues behind other agents' runs either way. Ran sase memory init --no-commit to regenerate AGENTS.md/CLAUDE.md/GEMINI.md/OPENCODE.md/QWEN.md and sase/memory/README.md; verified the corrected text propagated into AGENTS.md and CLAUDE.md.

## Lineage

```mermaid
flowchart TD
    n0["sase-gm: sase/memory/build_and_run.md still claims the diff-scoped lane \"takes no suite-gate lease\" [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-gm](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gm/README.md) | [sase-gm](README.md) | 0 |
