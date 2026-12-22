# Bead: sase-23a — test\_agents\_bare\_wait\_prompt\_inlay\_png\_snapshot sometimes expands the Agent Turn header on parallel capture

[Bead Pages](../README.md) / sase-23a

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21t.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21t.land/README.md) · **Size:** large
**Created:** 2026-12-22 12:25:48 EST

## Description

Proposed by sase-21t.2 #7. The test presses d after tab and agent count are ready, then waits on RAW PROMPT and the target name. Neither assertion pins the pre-key fold state or which subject owns the header. Distinguish a worker-order leak from a detail selection race and stabilize the intended collapsed header without accepting an expanded golden or weakening comparison. Introduced in 2874fe9f34.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_macro.py::test_agents_bare_wait_prompt_inlay_png_snapshot`
- **Repro:** `just test-visual`

At faf20ae2fa parallel update 7fab1cd3d5ed4930979b51806ea92b2b captured the expanded Agent Turn header with ▲ d less, while isolation and all 53 sampled CI runs showed the collapsed golden. Check 61b0f0c436d549c9834fdbb03d40e802 matched only on serial recapture. The rejected capture was never committed.

## Lineage

```mermaid
flowchart TD
    n0["sase-23a: test_agents_bare_wait_prompt_inlay_png_snapshot sometimes expands the Agent Turn header on parallel capture [open]"]
```
