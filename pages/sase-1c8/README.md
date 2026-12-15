# Bead: sase-1c8 — Route triage\_show and receipt load\_triage\_facts verdict request-building through the shared verdict\_summary\_for\_runs helper in sase-core

[Bead Pages](../README.md) / sase-1c8

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1bt.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1bt.land.md) · **Size:** medium
**Created:** 2026-09-28 14:29:07 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ah][1] | E4 verdict receipts owns receipt.rs load_triage_facts; dedup must keep receipt verdict provenance byte-identical |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ah/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1bt.1 (core-glance phase of epic sase-1bt), PROPOSED FOLLOW-UP #2; triaged by sase-1bt.land.

Three sase-core code paths now build `tool_run_triage_verdict` requests from stored run facts:

- `crates/sase_core/src/tool_run/projection/shared.rs` `verdict_summary_for_runs` (added by sase-1bt.1; batched `run_id IN (...)` lookups, used by live glance / briefs / node summaries / detail),
- `crates/sase_core/src/tool_run/store/triage.rs` `triage_show` (~line 558),
- `crates/sase_core/src/tool_run/store/receipt.rs` `load_triage_facts` (~line 270).

The shared helper's doc comment says it mirrors `triage_show`'s request-building semantics and that the two store-side copies stay separate "until their outputs are proven identical". The epic plan (C0) deliberately left them as copies to keep the phase scoped.

Remediation: add a parity test over a fixture corpus (stageful/stageless, untriaged, unparsed failed stage, env-extractor setup marker, recipe/triaged timestamps, legacy stores without `terminal_cause` or triage tables) that asserts the three request builders produce identical `tool_run_triage_verdict` inputs; then route `triage_show` and `load_triage_facts` through one shared request-building helper (single-run callers can pass a one-element slice). Receipt verdict provenance must stay byte-identical. Coordinate with epic sase-1ah (E4 verdict receipts) if it is still touching `receipt.rs`.

---

\## Feature proposal

Deduplicate ToolRun verdict request-building in sase-core onto one shared helper after proving the three copies produce identical tool_run_triage_verdict inputs

Epic sase-1bt plan C0 deliberately left triage_show and receipt load_triage_facts on their own copies; changing receipt verdict inputs is a sase-core refactor outside the TUI-surfaces epic

## Lineage

```mermaid
flowchart TD
    n0["sase-1c8: Route triage_show and receipt load_triage_facts verdict request-building through the shared verdict_summary_for_runs helper in sase-core [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.q.mus][1] | E6-E8 worth evaluation | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.mus/README.md

<!-- sase:referenced-by:end -->
