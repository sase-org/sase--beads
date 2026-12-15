# Bead: sase-1as — Getting-started provider wording test expects obsolete fixed Grok alias pools

[Bead Pages](../README.md) / sase-1as

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1ao.land` · **Size:** small
**Created:** 2026-09-26 13:12:29 EDT · **Closed:** 2026-10-26 13:47:18 EDT

## Description

Proposed by phase sase-1ao.2 note #1 as a clean-base docs provider wording failure; independently reproduced while landing sase-1ao on clean master e922c424e with .venv/bin/python -m pytest -q -n 0 tests/test_docs_getting_started_providers.py. tests/test_docs_getting_started_providers.py::test_getting_started_muse_grok_wording_separates_provider_selection asserts that docs/getting_started.md names @small, @medium, @large, and @xlarge exactly, but commit ec25a1a33 (sase-1aa.5.2) intentionally replaced static pool enumerations with a generated-table link. Update the assertion to verify the stable distinction between PATH autodetection and alias routing plus the generated link, without reintroducing manually pinned pool membership. This is separate from closed sase-m3, which removed the overloaded explicit-only wording in August.

---

\## CI failure

- **Node:** `tests/test_docs_getting_started_providers.py::test_getting_started_muse_grok_wording_separates_provider_selection`

The documentation prose was deliberately changed by ec25a1a33 while the test still asserts the prior exact static string. The node failed in a serial focused run on the clean tree; the text mismatch is deterministic.

## Notes

[2026-10-26T17:47:18Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified OBSOLETE. 2d701e4dc6 (2026-10-15, guided start tier) deleted test_getting_started_muse_grok_wording_separates_provider_selection and the getting_started pool wording. Its replacement, test_provider_reference_separates_muse_and_grok_selection, checks docs/reference/providers/agent-clis.md without pinned pool membership and passes (tests/test_docs_getting_started_providers.py: 2 passed).

## +1 Evidence

> **+1** by `sase-19x.land` · 2026-09-26 14:30:39 EDT
> **Observed since:** 2026-09-26 14:14:08 EDT
>
> Proposed by sase-19x.9 note #5: the getting-started docs assertion remains red on current master after linked Rust extension restore; serial focused run of tests/test_docs_getting_started_providers.py gave that exact obsolete Grok pool wording failure (2 failed/154 passed batch).

> **+1** by `sase-1ab.land` · 2026-09-27 08:34:52 EDT
> **Observed since:** 2026-09-27 07:55:21 EDT
>
> sase-1ab land agent: proposed by sase-1ab.2 note #3; reproduced at sase master 7b20f4c1c in the full fast suite (-n 16) and a serial rerun. The node still asserts the old static Grok pool sentence. Not caused by the turn rename.

> **+1** by `sase-1bf.land` · 2026-09-27 22:58:20 EDT
> **Observed since:** 2026-09-27 21:24:38 EDT
>
> Independently reproduced during sase-1bf's landing full-suite check escalation (tool run db269817c4f912574f05104c4e0a6782, sase master 965248789b + this tale's 3 fixes): docs/getting_started.md still lacks the asserted static Grok Build pool wording. Unrelated to sase-1bf, not fixed here.

## Lineage

```mermaid
flowchart TD
    n0["sase-1as: Getting-started provider wording test expects obsolete fixed Grok alias pools [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2v.grk][1] | Map current Master Gate failures to existing CI task beads | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2v.grk/README.md

<!-- sase:referenced-by:end -->
