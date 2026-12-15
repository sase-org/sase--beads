# Bead: sase-1xw — blog\_import callouts publish as literal '!!! note' text after the Prettier pass

[Bead Pages](../README.md) / sase-1xw

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.98.cld` · **Size:** small
**Created:** 2026-12-13 19:03:25 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1x2][1] | Both are blog_import publish-gate gaps in tools/blog_import; a worker may fix them together |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1x2/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `tools/blog_import _convert_callout, format_with_prettier, verify_built_post`

Reproduced on master `c341e1a305` with the committed fixture and the repo's own Prettier 3.8.1 (`proseWrap: always`):

1. Run `npm install` (what `just blog-preview` and `just blog-publish` do through `_setup-prettier`) so `node_modules/.bin/prettier` exists.
2. Call `convert_note(tests/fixtures/blog_import/essay.md, mode="publish", repo_root=<repo>)` with its default `prettier=True`.
3. The returned Markdown holds `!!! note "Remember" Admonitions convert.` on one line, and `??? tip "Peek" Collapsible body.` on one line. `blocks_publish` is False and nothing is reported.
4. Rendering that with the `admonition` and `pymdownx.details` extensions gives `<p>!!! note "Remember" Admonitions convert.</p>`: literal marker text, no box. The portable copy breaks the same way, because `_portable_admonitions` no longer matches the header line.

Root cause: `_convert_callout` emits the `!!!`/`???` header directly followed by the indented body. With no blank line between them, Prettier reads both as one paragraph and reflows them. Every blog_import test passes `prettier=False` or `--no-prettier`, and neither `verify_built_post` nor `fixture-check` looks for a rendered admonition, so nothing catches it.

Fix checked by hand: with one blank line after the header, Prettier leaves the block alone and it renders as `<div class="admonition note">`. Existing docs pages already use that form. Add a test that runs the real Prettier pass, and make `verify_built_post` fail on a paragraph that starts with `!!!` or `???`.


Any blog post that uses a callout would publish with raw `!!! note "..."` text in the paragraph, on the site and in the portable mirror copy. `just blog-publish` would pass. No post uses a callout today, so nothing live is broken.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xw: blog_import callouts publish as literal '!!! note' text after the Prettier pass [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.98.cld][1] | Verify the draft before marking it ready | 1 |
| read-by | [agent:research.98.final][2] | Verify blog_import Prettier/admonition bug bead exists and its status for research consolidation | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.98.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.98.final/README.md

<!-- sase:referenced-by:end -->
