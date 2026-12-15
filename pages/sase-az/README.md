# Bead: sase-az — Unified "Copy as…" palette

[Bead Pages](../README.md) / sase-az

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-az.land`
**Created:** 2026-07-29 19:12:27 EDT · **Closed:** 2026-07-29 22:23:20 EDT
**Plan:** [202607/copy\_as\_palette.md](https://github.com/sase-org/sase--plans/blob/main/202607/copy_as_palette.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/copy_as_palette.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/copy_as_palette.md

<!-- sase:links:end -->

## Description

Pressing the copy prefix anywhere in ACE opens one beautiful, discoverable "Copy as…" palette: every existing copy target keeps its key as an accelerator, new Markdown-link and metadata-JSON representations join the reference/path/contents targets, marked sets pluralize into paste-ready forms, the artifact-files modal gains the full file-kind representation set, and every copy in the TUI rides one delivery seam that pairs OSC 52 with the subprocess adapter, names exactly what was copied, and leaves the generated text selectable when no transport works.

## Notes

[2026-07-30T02:23:20Z · sase-az.land] Re-verified phase commits 77ec8798e (delivery), cf844c3e5 (registry/representations), 3da9140b4 (palette), and 132bd79c7 (artifact-files modal), plus all four child beads closed/done. Completed Files integration with the full warm-only palette vocabulary, compatibility-preserving %L link and %j JSON keys, dispatcher-collision precedence, shared link/JSON representation routing, dead JSON-branch cleanup, and mixed text/binary partial counts. Validation: 159 focused clipboard/palette/files/help tests passed; direct clipboard sweep finds only actions/clipboard/_delivery.py; just check passed formatting, keep-sorted, Ruff, mypy, pyscripts, changelog, Symvision, and toobig before the known plans-sidecar prompt/reverse-link validator stopped on 8 unrelated errors; full just test reached 24,104 passed and 7 skipped with one unrelated gate-debug ordering race that passed in isolation and one intentional Help golden delta; after inspection/update, the complete visual lane passed 388 with 1 skip.

[2026-07-30T02:25:31Z · sase-az.land] Post-close landing verification: just symvision is clean with no stale epic exemptions or dead-symbol cleanup required; the complete visual suite passes 388 tests with 1 skip after inspecting and accepting the intentional Help-row scrollbar delta; the linked epic plan now has status: done as its only sidecar diff. Final-state just check again passes all formatting/lint/Symvision/toobig stages and stops only on the same 8 unrelated plans-sidecar prompt/reverse-link validation errors.

[2026-07-30T02:26:41Z · sase-az.land] Finalizer verification: 159 focused tests passed; visual suite 388 passed and 1 skipped; post-close Symvision clean; just check passed all code-quality lanes and stopped only on eight unrelated pre-existing plans-sidecar link errors.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-az.1](sase-az.1.md) | One clipboard delivery seam with OSC 52 and a selectable fallback | ✓ closed | medium | 2026-07-29 | 1 | 1 |
| [sase-az.2](sase-az.2.md) | Representation targets and one copy-target registry | ✓ closed | medium | 2026-07-29 | 1 | 1 |
| [sase-az.3](sase-az.3.md) | The Copy-as palette modal | ✓ closed | large | 2026-07-29 | 1 | 1 |
| [sase-az.4](sase-az.4.md) | File-kind representations in the artifact-files modal | ✓ closed | medium | 2026-07-29 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-az: Unified \"Copy as…\" palette [closed]"]
    n1["sase-az.1: One clipboard delivery seam with OSC 52 and a selectable fallback [closed]"]
    n2["sase-az.2: Representation targets and one copy-target registry [closed]"]
    n3["sase-az.3: The Copy-as palette modal [closed]"]
    n4["sase-az.4: File-kind representations in the artifact-files modal [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-az.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-az.1/README.md) | [sase-az.1](sase-az.1.md) | 1 |
| [bbugyi200.athena.sase-az.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-az.2/README.md) | [sase-az.2](sase-az.2.md) | 1 |
| [bbugyi200.athena.sase-az.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-az.3.md) | [sase-az.3](sase-az.3.md) | 1 |
| [bbugyi200.athena.sase-az.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-az.4/README.md) | [sase-az.4](sase-az.4.md) | 1 |
| [bbugyi200.athena.sase-az.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-az.land.md) | [sase-az](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`77ec879`](https://github.com/sase-org/sase/commit/77ec8798e0c6f435e3b32a4f24e161ce268fb81f) | feat(ace): unify clipboard delivery | [sase-az.1](sase-az.1.md) | 2026-07-29 19:50:42 EDT |
| sase | [`cf844c3`](https://github.com/sase-org/sase/commit/cf844c3e5d574d7c8898a73fd36cba686c17a6ad) | feat(ace): add paste-ready copy representations | [sase-az.2](sase-az.2.md) | 2026-07-29 20:27:20 EDT |
| sase | [`3da9140`](https://github.com/sase-org/sase/commit/3da9140b4968f590f84ace1db91f21c565746381) | feat(ace): add contextual Copy as palette | [sase-az.3](sase-az.3.md) | 2026-07-29 21:14:52 EDT |
| sase | [`132bd79`](https://github.com/sase-org/sase/commit/132bd79c77d514bc109d3fecf0a6d2a4a0c0bc02) | feat(ace): add artifact file copy representations | [sase-az.4](sase-az.4.md) | 2026-07-29 21:51:16 EDT |
| sase | [`86fb630`](https://github.com/sase-org/sase/commit/86fb630bb8315f86895a48ac4a9be1a9243e8612) | feat(ace): complete Files copy-as palette | [sase-az](README.md) | 2026-07-29 22:28:02 EDT |
| sase--plans | [`sase--plans@a8eb1ed`](https://github.com/sase-org/sase--plans/commit/a8eb1ed00944a60f8c107671c43ad74961feb3fd) | docs(plans): mark copy-as palette complete | [sase-az](README.md) | 2026-07-29 22:29:17 EDT |
