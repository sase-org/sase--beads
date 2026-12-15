# Bead: sase-1l8 — test\_new\_project\_bare\_git\_create\_and\_review\_hide\_visibility\_png\_snapshots times out on create check

[Bead Pages](../README.md) / sase-1l8

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1kx.5.3.3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1kx.5.3.3.land.md) · **Size:** large
**Created:** 2026-10-15 05:44:47 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1m9][1] | Adjacent New Project readiness coverage; configure-preview debounce is distinct from the visual create-check timeout |
| related | [bead:sase-1mi][2] | Adjacent create-stage coverage; this fast collision assertion differs from the visual availability timeout |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1m9/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1mi/README.md

<!-- sase:links:end -->

## Description

Discovered independently by the lander for sase-1kx.5.3.3 while reviewing publication phase sase-1kx.5.3.3.2 note #2. Both observed CI runs used be73b6021ac29d8fcad2cb897192bc6455a47e2b, with no source change between fail and pass. The epic changes nine other visual fixture files, not this node or its implementation.

Full CI 38683274240, visual job 116275103654 timed out after 15s waiting for create check settled. The SVG shows Bare git loading cached candidates, no owners available, and Checking name availability. Same-SHA Full CI 38698824253 visual job 116305071749 passed this node (its only failures were single_main_paged and Tool Runs cards; 1364 passed).

Observed pair: 1 failure / 1 pass in full parallel CI. No isolated serial reproduction is claimed. Root cause unproven, so size large is intentional.

Identify why seeded provider/check state remains in flight under the full visual lane. Preserve the bare-git visibility assertions and existing timeout; fix the proven fixture isolation, scheduling, or product defect and demonstrate stable capture without rebaselining a loading state.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_new_project_create.py::test_new_project_bare_git_create_and_review_hide_visibility_png_snapshots`
- **Repro:** `Full CI full.yml on master (parallel lane)`

Discovered independently by the lander for sase-1kx.5.3.3 while reviewing publication phase sase-1kx.5.3.3.2 note #2. Both observed CI runs used be73b6021ac29d8fcad2cb897192bc6455a47e2b, with no source change between fail and pass. The epic changes nine other visual fixture files, not this node or its implementation.

Full CI 38683274240, visual job 116275103654 timed out after 15s waiting for create check settled. The SVG shows Bare git loading cached candidates, no owners available, and Checking name availability. Same-SHA Full CI 38698824253 visual job 116305071749 passed this node (its only failures were single_main_paged and Tool Runs cards; 1364 passed).

Observed pair: 1 failure / 1 pass in full parallel CI. No isolated serial reproduction is claimed. Root cause unproven, so size large is intentional.

Identify why seeded provider/check state remains in flight under the full visual lane. Preserve the bare-git visibility assertions and existing timeout; fix the proven fixture isolation, scheduling, or product defect and demonstrate stable capture without rebaselining a loading state.

## References

- file:explicit:9dbb8a7a761400203c1c56f0

## Lineage

```mermaid
flowchart TD
    n0["sase-1l8: test_new_project_bare_git_create_and_review_hide_visibility_png_snapshots times out on create check [ready]"]
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`0ade0ea`](https://github.com/sase-org/sase/commit/0ade0ea388e4bed96ae994db932f186dc7061853) | fix: Strip duplicate VCS prefix from prompt history selection (sase-1l8) | [sase-1l8](README.md) | 2026-02-19 20:49:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1kx.5.3.3.3.1--2][1] | Check whether timeband_many-versions missing-chrome drift is already tracked | 1 |
| read-by | [agent:sase-1mk.6--1][2] | Confirm the adjacent New Project init test that this phase stress run covered | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1kx.5.3.3.3.1.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1mk.6.md

<!-- sase:referenced-by:end -->
