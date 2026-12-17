# Bead: sase-1zn — install-venv ignores uv.lock, so CI floats dev deps (pytest-xdist 3.9.0 broke every push)

[Bead Pages](../README.md) / sase-1zn

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zk.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.land/README.md) · **Size:** medium
**Created:** 2026-12-16 21:45:56 EST

## Description

\## Bug

- **Location:** `Justfile:_install-venv (uv pip install -e .[dev]); .github/actions/setup-sase/action.yml`

`Justfile` `_install-venv` (line ~236) installs the checkout with
`uv pip install --python .venv/bin/python --no-sources ... -e ".[dev]"`. That command resolves
dev dependencies fresh from PyPI and never reads `uv.lock`. Every CI job installs through
`.github/actions/setup-sase` -> `just install-venv` / `install-venv-visual`, so hosted CI floats to
whatever is newest while `uv.lock` pins something else.

Concrete harm: `uv.lock` pins pytest-xdist 3.8.0, but Master Gate floated to 3.9.0 (confirmed in
run 49917677641 shard 8 log: `xdist-3.9.0`, Python 3.12.16). xdist 3.9.0 added a third
`group_names` argument to `add_node_collection`, which INTERNALERROR'd every Master Gate shard 8
and Full CI leg for about three weeks (sase-1xs). Epic sase-1zk phase 1 (03884bc754) made
`tests/_contention_shards.py` accept both shapes. The plan for epic sase-1zk chose
`ci_dep_float = tests_only` and deferred the install change to this bead.

Repro: `grep -n 'e ".\[' Justfile` shows the unlocked editable install, and
`grep -A1 'name = "pytest-xdist"' uv.lock` shows 3.8.0, while hosted logs show 3.9.0.


Any upstream dev-dependency release can turn Master Gate and Full CI red with no repo change.
Local checkouts and CI then disagree (local stale venvs often match the lock, hosted runners never
do). Fix direction: install dev deps from the lock, for example `uv export --frozen --extra dev`
as constraints or `uv sync --locked`. Keep `--no-sources` and the sase-core wheel override intact
(see `_core-overrides-arg`), and leave a deliberate path for bumping the lock.

## Lineage

```mermaid
flowchart TD
    n0["sase-1zn: install-venv ignores uv.lock, so CI floats dev deps (pytest-xdist 3.9.0 broke every push) [open]"]
```
