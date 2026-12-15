# Bead: sase-1d0 — Expand @attachment:\<bead\>/\<name\> in prompts and allow cross-bead attachment reuse

[Bead Pages](../README.md) / sase-1d0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ck.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ck.land/README.md) · **Size:** large
**Created:** 2026-09-29 23:51:19 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ck][1] | Follow-up proposed during the bead note attachments epic; its plan and phases define the attachment grammar, stores, and surfaces |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ck/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Let the prompt @-reference pipeline expand attachment:<bead-id>/<name> refs. They would materialize the extension-preserving view path, or fetch it from the private store, so agents receive the file. Also let a note on one bead reuse another bead's attachment by digest without re-ingesting it.


Epic sase-1ck registered the attachment artifact-ref kind only for sase artifact path/open/read and pager links. Its grammar limits @attachment:<name> reuse to the same bead roster. Prompt expansion and cross-bead reuse are new surfaces outside the epic plan.

## Lineage

```mermaid
flowchart TD
    n0["sase-1d0: Expand @attachment:&lt;bead&gt;/&lt;name&gt; in prompts and allow cross-bead attachment reuse [ready]"]
```
