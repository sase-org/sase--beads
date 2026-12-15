# Bead: sase-12o — Keep installed shell completion fresh across SASE upgrades

[Bead Pages](../README.md) / sase-12o

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.0f` · **Assignee:** `sase-12o.land`
**Created:** 2026-09-18 06:05:19 EDT
**Plan:** [202609/completion\_freshness.md](https://github.com/sase-org/sase--plans/blob/main/202609/completion_freshness.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/completion_freshness.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-1su][2] | Concrete model candidate expansion must preserve the loader and grammar freshness guarantees of this active epic. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/completion_freshness.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1su/README.md

<!-- sase:links:end -->

## Description

Bash, fish, and zsh completion follow the installed SASE command tree after upgrades, including screenshot, with the same behavior on machines with and without chezmoi and without rebuilding the parser on every completion.

## Notes

[2026-09-18T19:17:57Z · bryanbugyi34@gmail.com] See the ~/tmp/sase_12o_error.txt file for the error I'm now seeing when trying to complete with <tab>. Fix this before landing.

[2026-09-19T00:11:00Z · 0nc--code] DISCOVERED ISSUE: During confirm_prompt_submit_on_enter verification on 2026-09-18, the escalated just check full-suite scoped lane reported tests/completion/test_loader.py::test_fish_loader_sources_grammar_once_and_skips_later_ensure as a real failure. Focused rerun confirmed it is stable on this tree: .venv/bin/python -m pytest tests/completion/test_loader.py::test_fish_loader_sources_grammar_once_and_skips_later_ensure -q fails with _ensure_call_count(log) == 2, expected 1. This is unrelated to the prompt-submit changes and belongs to the active shell-completion freshness epic because the node exercises the fish loader's cached grammar/ensure behavior.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-12o.1](sase-12o.1.md) | Cached grammar resolution and portable shell loaders | ✓ closed | medium | 2026-09-18 | 1 | 1 |
| [sase-12o.2](sase-12o.2.md) | Install, refresh, update, and diagnostic integration | ✓ closed | medium | 2026-09-18 | 1 | 1 |
| [sase-12o.3](sase-12o.3.md) | Chezmoi migration and upgrade regression coverage | ✓ closed | medium | 2026-09-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-12o: Keep installed shell completion fresh across SASE upgrades [in_progress]"]
    n1["sase-12o.1: Cached grammar resolution and portable shell loaders [closed]"]
    n2["sase-12o.2: Install, refresh, update, and diagnostic integration [closed]"]
    n3["sase-12o.3: Chezmoi migration and upgrade regression coverage [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-12o.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-12o.1/README.md) | [sase-12o.1](sase-12o.1.md) | 1 |
| [bbugyi200.apollo.sase-12o.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-12o.2/README.md) | [sase-12o.2](sase-12o.2.md) | 1 |
| [bbugyi200.apollo.sase-12o.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-12o.3/README.md) | [sase-12o.3](sase-12o.3.md) | 1 |
| [bbugyi200.apollo.sase-12o.land](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.apollo.sase-12o.land.md) | [sase-12o](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`22c6659`](https://github.com/sase-org/sase/commit/22c66592f715eadcebc45973361c5f24c7cfcae0) | feat(completion): cache runtime grammars and loaders | [sase-12o.1](sase-12o.1.md) | 2026-09-18 09:00:32 EDT |
| sase | [`f28c666`](https://github.com/sase-org/sase/commit/f28c666bdbcad3d9c7f86f85b82c5370cfad620a) | feat(completion): refresh stamped installs as loaders | [sase-12o.2](sase-12o.2.md) | 2026-09-18 09:53:31 EDT |
| sase | [`0320dae`](https://github.com/sase-org/sase/commit/0320daed701fe0b6b8b23a35667d56ca557190c4) | feat(completion): migrate chezmoi to portable loaders | [sase-12o.3](sase-12o.3.md) | 2026-09-18 15:04:15 EDT |
| sase | [`b6183a1`](https://github.com/sase-org/sase/commit/b6183a14cd26f0910ff1570f264d20f10aa62aaa) | fix(completion): publish grammar cache as one recoverable generation | [sase-12o](README.md) | 2026-09-18 16:16:53 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:9n--3][1] | Determine whether the zsh alias-completion timeout belongs to the active shell-loader epic | 1 |
| read-by | [agent:sase-1ss.land][2] | Determine whether concrete shell model completion is already active epic scope | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.9n.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ss.land/README.md

<!-- sase:referenced-by:end -->
