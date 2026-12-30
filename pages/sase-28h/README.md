# Bead: sase-28h — A scheduled prompt with \`%q:.8x\` gets a second budget and fails to launch

[Bead Pages](../README.md) / sase-28h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.hypnos.sase-28f](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.hypnos.sase-28f/README.md) · **Size:** small
**Created:** 2026-12-29 22:06:56 EST

## Description

`_has_queue_runners_directive` in `src/sase/macro/_directive_scan.py` looks for a digit right after `%q:` or `%q(`. It therefore misses valid budgets such as `%q:.8x` and `%q(.8x)`, and a positional budget after another field, such as `%q(p=1, .8x)`.

`src/sase/axe/chop_proposal_models.py` uses this check to decide whether to add the job's own `wait_runners` budget. When it misses the budget, the prompt gets two.

Suggested fix: read the queue occurrences with `collect_queue_directive_occurrences` and the Rust contract instead of a second regex.

---

\## Bug

- **Location:** `src/sase/macro/_directive_scan.py (_has_queue_runners_directive)`

has_runner_threshold_directive("%q:.8x go") returns False, but True for "%q:0.8x go". Extracting "%queue(capacity=5)\n%q:.8x go" then raises "Duplicate %queue capacity assignment is not allowed".

Scheduler jobs with wait_runners set cannot launch a prompt that spells its budget this way.

## Lineage

```mermaid
flowchart TD
    n0["sase-28h: A scheduled prompt with `%q:.8x` gets a second budget and fails to launch [open]"]
```
