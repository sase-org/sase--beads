# Bead: sase-1mm — Hand-edited research sidecar README (Topic Tags) makes init repo --check and every just check fail

[Bead Pages](../README.md) / sase-1mm

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.22.linker.w0--1` · **Size:** small
**Created:** 2026-10-18 15:28:58 EDT · **Closed:** 2026-10-19 08:39:39 EDT

## Description

\## Bug

- **Location:** `sase/repos/research/README.md (generated from src/sase/sdd/templates/sidecar-research-README.md)`

In any sase workspace whose research sidecar is at or after research commit
`dcbfd0dc` ("docs(research): tag recent PyPI release reliability research",
2026-10-18 15:18Z, agent bbugyi200.apollo.8y), run:

\```bash
.venv/bin/sase init repo --check --diff
\```

It reports `~ update sase/repos/research/README.md −5` and wants to delete the
hand-added `## Topic Tags` section (the paragraph linking `TAGS.md`). Because
`sase validate` runs `init repo --check`, the `SASE validation` stage of
`just check` exits 1 in every workspace.

Root cause: the research sidecar README is an exact-match generated file
(`expected_sdd_sidecar_files` in `src/sase/sdd/_init_files.py` renders
`src/sase/sdd/templates/sidecar-research-README.md`), and dcbfd0dc edited it by
hand instead of changing the template. The template is shared by every project's
research sidecar, while `TAGS.md` exists only in sase's, so copying the section
into the template as-is would leave a broken link elsewhere.

Fix options: move the TAGS.md pointer out of the generated README and restore it
with `sase init repo`, or make tags a supported research-sidecar convention
(template section plus a generated or optional TAGS.md).


Every agent's `just check` / `sase tool run check` fails at `SASE validation` with
an UNKNOWN triage verdict, which invalidates prepared host-completion monitors
and forces recovery turns (seen on run 3891654a59c214244e5ab44bec12bdb1, ws12, and
734ca9c967854080278f0798d09b0048).

## Notes

[2026-10-18T20:45:04Z · sase-1mk.land] Owned by the nested child epic of sase-1mk (phase research-readme), which restores the generated research README so Master Gate/Full CI lint and every local sase validate pass again; its lander closes this bead with release evidence. Do not launch a separate worker.

[2026-10-19T12:39:39Z · sase-1mk.9.7.land] Fixed by phase sase-1mk.9.1; init repo --check and validation passed. Release Full CI 39229885153 and Master Gate 39237716543 passed. Evidence: file:explicit:588c932adae1aadce88ef449.

## Lineage

```mermaid
flowchart TD
    n0["sase-1mm: Hand-edited research sidecar README (Topic Tags) makes init repo --check and every just check fail [closed]"]
```
