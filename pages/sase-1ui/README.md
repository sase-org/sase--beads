# Bead: sase-1ui — test\_handler\_output\_passes\_prettier\_check fails under bare pytest in an agent shell but passes in sase tool run check

[Bead Pages](../README.md) / sase-1ui

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1tz.3.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.3.1.land/README.md) · **Size:** large
**Created:** 2026-11-20 13:36:12 EST

## Description

Proposed by phase bead sase-1tz.3.1.9 (bundle_trim, note #4) and seen again by sase-1tz.3.1.4 (note #6); filed by the sase-1tz.3.1 land agent.

`tests/main/test_init_skills_formatting.py::test_handler_output_passes_prettier_check` fails deterministically under bare `.venv/bin/python -m pytest` from a SASE agent shell on the clean master tree (reproduced 2026-11-20 on f6b4344d87 in this land agent's workspace). It passes inside `sase tool run check`.

Observed: the generated `SKILL.md` under the test's tmp home is not re-wrapped. The body keeps the stub's hard wrap from `tests/main/init_skills_handler_helpers.py::stub_under_wrapped_skill`, so `prettier --prose-wrap=always --print-width=88 --parser=markdown --check` exits 1. `prettier` on PATH is the nvm global 3.8.1, the same version as the repo's `node_modules/.bin/prettier`, so a version skew is ruled out. The handler's formatting path (`src/sase/main/init_skills_handler.py` `_format_skill_outputs`, with `use_prettier` gating) appears not to run, or to run differently, in the bare environment. The root cause, likely an environment variable or config the `sase tool run` wrapper sets or scrubs, is not yet established.

Impact: phase agents running focused suites with bare pytest see a red test that looks like a regression and spend time proving it is pre-existing. The test should be hermetic: either pin the environment it depends on, or skip with a clear reason when the formatter is not active.

---

\## Bug

- **Location:** `tests/main/test_init_skills_formatting.py:26-53; src/sase/main/init_skills_handler.py _format_skill_outputs`

From a SASE agent shell on master f6b4344d87: .venv/bin/python -m pytest -q -p no:cacheprovider tests/main/test_init_skills_formatting.py::test_handler_output_passes_prettier_check -> prettier --check exits 1 on an unwrapped SKILL.md; passes inside sase tool run check.

## +1 Evidence

> **+1** by `sase-1vd.land` · 2026-11-26 19:15:25 EST
> **Observed since:** 2026-11-26 18:20:52 EST
>
> Root cause found by the sase-1vd land agent: prettier 3 reads .gitignore as an ignore file by default, and sase's .gitignore lists '.cache/'. Agent shells set TMPDIR under ~/.cache/sase/tmp/agent-tmp/..., so _init_skills_rendering.format_unique_skill_outputs_batch writes its temp SKILL.md files there, and 'prettier --write' run from a sase checkout silently skips them (rc=0, no output, file unchanged). Repro: write an under-wrapped .md into a tempfile.mkdtemp() dir from the sase_13 workspace and run prettier --prose-wrap=always --print-width=88 --parser=markdown --write on it. It is unchanged from the workspace cwd and formatted from cwd=/ or under /tmp. Impact goes beyond the test: agent-run 'sase skill init' deploys write unformatted SKILL.md files. chezmoi 888098c1 (sase-1vd.7 deploy) re-wrapped 'Before doing anything else, run this command to record that you\nare using this skill:', and d4cb694c kept that. Likely fixes: pass --ignore-path with an empty file, or run prettier with cwd set to the temp dir.

> **+1** by `sase-1w3.land` · 2026-12-01 16:57:33 EST
> **Observed since:** 2026-12-01 16:51:16 EST
>
> Proposed again by sase-1w3.1 note #1. Independently reproduced at master 5c1291d83d on 2026-12-01 with .venv/bin/python -m pytest -q tests/main/test_init_skills_formatting.py::test_handler_output_passes_prettier_check: generated SKILL.md fails prettier --check under the inherited long .cache TMPDIR. Phase ToolRun 8539fbb21e2974eeb8d879e4c4e88299 also records it; no agy or reader change touches skill formatting. Existing task and its ignore-path diagnosis own this follow-up.

## References

- file:explicit:3bc65282f02451a54bf8daa3

## Lineage

```mermaid
flowchart TD
    n0["sase-1ui: test_handler_output_passes_prettier_check fails under bare pytest in an agent shell but passes in sase tool run check [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1vd.land][1] | Need the candidate report to judge duplicates of sase-1vd follow-ups | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vd.land/README.md

<!-- sase:referenced-by:end -->
