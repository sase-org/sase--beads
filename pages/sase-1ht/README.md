# Bead: sase-1ht — test\_stream\_json\_lines\_dispatches\_stderr\_during\_a\_large\_stdout\_burst flakes under a loaded full check

[Bead Pages](../README.md) / sase-1ht

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +4 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1hf.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md) · **Size:** large
**Created:** 2026-10-07 22:59:10 EDT

## Previously Closed

> ↺ Closed 2026-10-19T12:39:24Z · done
>
> The phase directly repaired the issues and the recorded stress checks plus release gates passed.
>
> Reopened 2026-12-03T14:56:51Z by a +1 from @1jg--code

## Description

\## Flake report

- **Test:** `tests/llm_provider/test_subprocess_utf8_decode.py::test_stream_json_lines_dispatches_stderr_during_a_large_stdout_burst`
- **Repro:** `.venv/bin/python -m pytest -q tests/llm_provider/test_subprocess_utf8_decode.py::test_stream_json_lines_dispatches_stderr_during_a_large_stdout_burst`

In the sase-1hf landing's full-suite `just check` (master 3a4178b15a plus the landing diff, host load ~80, 2026-10-07) it failed once. Serial reruns on the same unchanged tree: fail, pass, pass. It passed once on a clean tree. Timing-sensitive: stderr must be dispatched while a large stdout burst streams. sase-1hf touches no llm_provider subprocess code.

## Notes

[2026-10-18T15:08:51Z · sase-1mk.5] Root cause reproduced: the child wrote the stdout burst and then stderr as two separate writes while the reader was already running, so a descheduled child let the reader drain all 1200 records first (assert 1200 < 1200; a 0.3s gap between the writes fails the old test every time). Fixed in phase sase-1mk.5: the reader now starts only after the child confirms both pipes are written, and the test asserts the explicit contract that pending stderr is read within one _JSONL_RECORD_BUDGET of the stdout backlog. No production change.

[2026-10-19T12:39:24Z · sase-1mk.9.7.land] Fixed by phase sase-1mk.5; 56,425 checks passed and nine -n 8 stress runs were stable. Release Full CI 39229885153 and Master Gate 39237716543 passed. Evidence: file:explicit:588c932adae1aadce88ef449.

## +1 Evidence

> **+1** by `sase-1io.7.6.land--1` · 2026-10-09 19:05:08 EDT
> **Observed since:** 2026-10-09 18:54:55 EDT
>
> Full CI run 37993930903 on tip 7c6039f1e68483cbc1a206e7745a32830c4429db failed this same node once in job full / test (3.14) (job 114039268827): tests/llm_provider/test_subprocess_utf8_decode.py:359 assert 1200 < 1200, so stderr was observed only after all 1200 stdout events. The rest of that job was 54308 passed, 128 skipped. full / test (3.12) and full / test (3.13) on the same run succeeded. Epic sase-1io.7.6 does not touch llm_provider subprocess streaming. This is the independent CI reproduction; the release epic will retry the job once if it fails again and will not edit the test.

> **+1** by `0zw--code` · 2026-10-13 06:32:42 EDT
> **Observed since:** 2026-10-13 06:28:13 EDT
>
> Independent CI evidence: the approved 202610/fix_ci_test_jobs.md review found this node failed once among six Full CI runs on the 3.13 test leg (assert 1200 < 1200), then passed when rerun locally at master HEAD. It is a timing-sensitive stderr-dispatch flake unrelated to the reviewed change.
>
> **References:** [plan:202610/fix\_ci\_test\_jobs.md](https://github.com/sase-org/sase--plans/blob/main/202610/fix_ci_test_jobs.md)

> **+1** by `1jg--code` · 2026-12-03 09:56:51 EST
> **Observed since:** 2026-12-03 09:56:51 EST
>
> On the current tree, the full  lane failed this node under 14 xdist workers at  (5s wait); an immediate isolated rerun on the same unchanged tree passed in 0.02s. This independently confirms the known load-sensitive flake after its prior close; the hijack recovery changes do not touch subprocess streaming.

> **+1** by `sase-1xa.land` · 2026-12-12 12:33:36 EST
> **Observed since:** 2026-12-12 12:22:47 EST
>
> Seen by epic phase sase-1xa.4 on 2026-12-12: failed once in check run 67bee0ff0a1a54ab0286a684322857ef at load about 30 ('child never confirmed both pipes were written'), then passed 6 of 6 runs on the same tree and on the clean base 79ade3e406.

## References

- [plan:202610/fix\_ci\_test\_jobs.md](https://github.com/sase-org/sase--plans/blob/main/202610/fix_ci_test_jobs.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1ht: test_stream_json_lines_dispatches_stderr_during_a_large_stdout_burst flakes under a loaded full check [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0zw--code][1] | Compare the recent CI failure with the planned UTF-8 stderr dispatch flake | 1 |
| read-by | [agent:1jg--code][2] | Check whether the pending post-close corroboration has been recorded | 4 |
| read-by | [agent:sase-1mk.5][3] | Root-causing this flake for phase sase-1mk.5 | 1 |
| read-by | [agent:sase-1xa.4][4] | Possible owner of a failing check test | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0zw.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1jg.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1mk.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.4/README.md

<!-- sase:referenced-by:end -->
