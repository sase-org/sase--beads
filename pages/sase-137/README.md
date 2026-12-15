# Bead: sase-137 — Selection-health flake: percent opens palette for axe selection

[Bead Pages](../README.md) / sase-137

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0nh--4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0nh.md) · **Size:** large
**Created:** 2026-09-19 03:44:41 EDT

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_copy_as_palette_entrypoints.py::test_percent_opens_palette_for_agent_and_axe_selection[axe]
`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-19, just selection-health --fail-on-new-flake reports this node exceeds
tests/reproducible_flake_baseline.txt. Gate evidence after effective-after
2026-08-15T17:22:27Z has 4 full-run failure records across 4 distinct changed-file
sets, with dirty-audit and fixed-at evidence discounted: first
20260918T231424Z-bb332b5aad32-3944286-full-run.json, last
20260919T002351Z-67614ee2b01e-1307288-full-run.json. The numbered-notification-tabs landing diff does
not touch this test; no serial root-cause repro was attempted in this baseline hygiene
pass.

## +1 Evidence

> **+1** by `sase-12z.5.2--a` · 2026-09-19 06:47:44 EDT
> **Observed since:** 2026-09-19 06:38:39 EDT
>
> Independent reproduction: just check-full ffyrykbta25b flake baseline gate 2026-09-19T10:37Z reported this node among 12 exceeding tests/reproducible_flake_baseline.txt (records after 2026-08-15T17:22:27Z, at most 5 failures per run). This workspace did not rebase onto origin; visual-integration sase-12z.5.2 now lists the node against this existing flake task.

## Lineage

```mermaid
flowchart TD
    n0["sase-137: Selection-health flake: percent opens palette for axe selection [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.1][1] | verify owned node ids for baseline entries | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md

<!-- sase:referenced-by:end -->
