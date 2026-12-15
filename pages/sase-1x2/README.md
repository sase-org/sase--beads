# Bead: sase-1x2 — blog\_import publish gate misses bare \[VERIFY\] markers (regex requires a colon)

[Bead Pages](../README.md) / sase-1x2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.il` · **Size:** small
**Created:** 2026-12-11 11:22:04 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1xw][1] | Both are blog_import publish-gate gaps in tools/blog_import; a worker may fix them together |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xw/README.md

<!-- sase:links:end -->

## Description

`tools/blog_import` blocks publishing on leftover `[VERIFY:` markers only. Its pattern `VERIFY_RE = re.compile(r"\[VERIFY:")` (tools/blog_import:106, checked at :352-359) misses the bare `[VERIFY]` form. The blog guides tell the author to use that form while dictating:

- research:202612/sase_blog_anchor_fold_playbook: "drop `[VERIFY]` tags"
- research:202612/sase_blog_next_steps, sitting 7: "tag it `[VERIFY]`"
- research:202612/sase_blog_conclusion_cue_cards: "Leave `[VERIFY]` tags in the manuscript"

Agent-written record tags (`[VERIFY on publish]`, `[VERIFY audio before quoting verbatim]`) and lowercase variants also pass the gate.

Suggested fix: match `(?i)\[VERIFY\b` (keep excluding inline code the way other checks do) and extend the content test in tests/test_blog_import_content.py with the bare, `on publish`, and lowercase spellings.

Found while researching the zettel `[VERIFY]` convention. Report: research:202612/sase_blog_verify_tags/sase_blog_verify_tags.md

---

\## Bug

- **Location:** `tools/blog_import:106 VERIFY_RE`

python3 -I -c 'import re; V=re.compile(r"\[VERIFY:"); [print(s, bool(V.search(s))) for s in ["[VERIFY: count]","[VERIFY]","[VERIFY on publish]","[verify: x]"]]'
Only `[VERIFY: count]` prints True. Equivalently, `just blog-preview` on a note whose prose contains `[VERIFY]` reports no `[VERIFY: marker` issue.


Unresolved fact-check markers can reach the published post before the Jan 12 launch; the fact-check lane relies on the gate as its backstop.

## References

- file:explicit:1098e9f583d3661c4b17b68c

## Lineage

```mermaid
flowchart TD
    n0["sase-1x2: blog_import publish gate misses bare [VERIFY] markers (regex requires a colon) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Evaluating bug task beads for ranked fix list | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md

<!-- sase:referenced-by:end -->
