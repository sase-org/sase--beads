# Bead: sase-tv — Re-render beads-directory-map.png: still shows AUTO-CLONE/EVERY WORKSPACE after beads went lazy

[Bead Pages](../README.md) / sase-tv

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0dq](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0dq.md) · **Size:** small
**Created:** 2026-08-25 15:19:09 EDT · **Closed:** 2026-09-18 12:14:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-te][1] | Same class of defect: a directory-map PNG asset (and its .prompt.md spec) drifted from its generated-doc labels after an unrelated behavior/rename change, and needs the same re-render treatment. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-te/README.md

<!-- sase:links:end -->

## Description

The lazy_beads_sidecar plan made the beads sidecar lazy by default (auto_clone: false) and updated src/sase/sdd/assets/beads-directory-map.png.prompt.md's alt text and deterministic labels accordingly (AUTO-CLONE / auto_clone: true / EVERY WORKSPACE -> ON DEMAND / LAZY / auto_clone: false, mirroring research-directory-map.png.prompt.md's lazy-clone wording). The committed src/sase/sdd/assets/beads-directory-map.png raster itself was not regenerated, since re-rendering needs an image-generation tool not available in that session. The prompt file now carries a 'Stale asset' note at its top.

---

\## Bug

- **Location:** `src/sase/sdd/assets/beads-directory-map.png (and its beads-directory-map.png.prompt.md spec)`

Follow the 'Final GPT Image Prompt' and 'Post-Processing' steps in beads-directory-map.png.prompt.md with an image-generation tool, then verify the rendered PNG matches the updated 'Deterministic Labels' section (ON DEMAND / LAZY / auto_clone: false / sase bead) instead of the old AUTO-CLONE / auto_clone: true / EVERY WORKSPACE wording.

The generated README shipped inside every beads sidecar repository embeds this PNG, so readers see wording that contradicts the sidecar's actual (lazy) clone behavior until it is re-rendered.

## Lineage

```mermaid
flowchart TD
    n0["sase-tv: Re-render beads-directory-map.png: still shows AUTO-CLONE/EVERY WORKSPACE after beads went lazy [closed]"]
```
