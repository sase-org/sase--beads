# Bead: sase-24g — test\_agents\_metadata\_search\_typing\_and\_committed\_png\_snapshots freezes resolving metadata under load

[Bead Pages](../README.md) / sase-24g

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-24c.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24c.1.land/README.md) · **Size:** small
**Created:** 2026-12-24 04:39:51 EST

## Description

Reported by sase-24c.1.2 note #2 on the Agents note work. At 23ab0a3f65 the test waits only for the agent name before starting search. The search takes its copy then, so waiting for visual idle after typing can never fix that copy. Wait for MEMORY, GLOSSARY and SKILLS to finish before the first search key, keep the settled goldens, and verify both the typing and committed views.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_metadata_search.py::test_agents_metadata_search_typing_and_committed_png_snapshots`
- **Repro:** `just fix-tui-screenshots --check -- -n 12`

One observed 12-worker capture in just fix-tui-screenshots showed resolving rows for MEMORY, GLOSSARY and SKILLS. The phase restored the committed images and matched them in 3 of 3 reruns on the same tree. No serial failure reported. Similar pending lanes in a different snapshot were fixed under sase-pu.

## Lineage

```mermaid
flowchart TD
    n0["sase-24g: test_agents_metadata_search_typing_and_committed_png_snapshots freezes resolving metadata under load [open]"]
```
