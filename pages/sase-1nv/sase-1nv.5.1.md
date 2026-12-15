# Bead: sase-1nv.5.1 — Finish the remaining publication recovery proof

[Bead Pages](../README.md) / [sase-1nv.5](sase-1nv.5.md) / sase-1nv.5.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1nv.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nv.5.md) · **Assignee:** `sase-1nv.5.1.land`
**Created:** 2026-10-26 18:05:03 EDT
**Plan:** [202610/finish\_publication\_recovery\_proof.md](https://github.com/sase-org/sase--plans/blob/main/202610/finish_publication_recovery_proof.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/finish_publication_recovery_proof.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/finish_publication_recovery_proof.md

<!-- sase:links:end -->

## Description

Prove named historical publication requests on Athena and Apollo and close only the enclosing phase sase-1nv.5.

## Notes

[2026-10-27T11:25:35Z · sase-1oh.land] DISCOVERED ISSUE (sase-1oh.land, sase master 887175c3e5): tests/agents_sync/test_cli.py::test_sync_help_distinguishes_full_cached_and_refresh_modes fails only on the Python 3.12 leg of Full CI run 40470130984 (7a860ff33e): assert '-k, --retry-key' in help_text. Root cause: sase-1nv.5.1.2 (aa97e544b0) asserts the 3.13+ argparse rendering. Python 3.12 renders a value-taking option as '-k KEY, --retry-key KEY', while store_true '-t, --retry-retired' matches on all versions. The 3.13 and 3.14 legs pass, and so does a local 3.14 venv. Routed here via /sase_new_task as the causally owning active epic; no task created.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1nv.5.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nv.5.1.land/README.md) | [sase-1nv.5.1](sase-1nv.5.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:17s][1] | Research: find which stranded beads block the WAITING sase-1nv/sase-1nf landers since Nov 1 | 1 |
| read-by | [agent:sase-1nv.5.1.1][2] | Need decisions list | 2 |
| read-by | [agent:sase-1nv.5.1.2][3] | Need epic DECISIONS and remaining phase context | 1 |
| read-by | [agent:sase-1q2.3][4] | Check ownership of the Python-specific sync help assertion | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.17s/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nv.5.1.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nv.5.1.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1q2.3/README.md

<!-- sase:referenced-by:end -->
