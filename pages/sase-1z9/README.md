# Bead: sase-1z9 — test\_disabled\_region\_in\_source\_stays\_literal fails once under scoped-check load

[Bead Pages](../README.md) / sase-1z9

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.1.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.1.1.land/README.md) · **Size:** large
**Created:** 2026-12-16 07:36:19 EST

## Description

Proposed by phase sase-1yx.2.1.1.1.2 (PROPOSED FOLLOW-UP note #3) of epic sase-1yx.2.1.1.1; filed by the land agent sase-1yx.2.1.1.1.land.

During that phase's `sase tool run check` e753b852, the scoped lane failed this node once under host load1 ~44:

\```
assert (tmp_path / "disabled-go-marker").exists() is False
\```

The same unchanged tree then passed the node alone and passed the whole file three times in a row (32/32 each). The phase diff is epic re-arm fact collection and does not touch cmdsub provenance. No existing flake bead tracks this node (searched closed and open tasks, including the last week of flake tasks). sase-1tc added the cmdsub source boundary and its phases are already closed; this one-off load failure is not unfinished work of that epic.

The land agent did not re-run the node. Fail rate from the phase record: 1 failure in the loaded scoped lane, then 1 isolated pass and 3 whole-file passes. Not reproduced serially.

---

\## Flake report

- **Test:** `tests/test_cmdsub_source_provenance.py::test_disabled_region_in_source_stays_literal`
- **Repro:** `sase tool run check (scoped lane); serial: .venv/bin/python -m pytest tests/test_cmdsub_source_provenance.py::test_disabled_region_in_source_stays_literal`

1 failure in the scoped lane of sase tool run check e753b852 (2026-12-15, host load1 ~44): assert (tmp_path / "disabled-go-marker").exists() is False. Then 1 isolated pass and 3 consecutive whole-file runs (32/32 each) on the unchanged tree. Not reproduced serially. Recorded by phase sase-1yx.2.1.1.1.2; the land agent did not re-run it. Unrelated to epic re-arm.

## Lineage

```mermaid
flowchart TD
    n0["sase-1z9: test_disabled_region_in_source_stays_literal fails once under scoped-check load [open]"]
```
