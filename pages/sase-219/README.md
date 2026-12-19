# Bead: sase-219 — sase-bob: raise sase\>=0.18.0 dependency floor once sase \>0.18.1 publishes to PyPI

[Bead Pages](../README.md) / sase-219

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** small
**Created:** 2026-12-19 09:11:49 EST

## Description

Proposed by phase sase-1yx.4.1.12 (forwarded on sase-1yx.4 note #38; partially mitigated in sase-1yx.4.1.land note #39). Verified `sase-bob/pyproject.toml` still pins `sase>=0.18.0` while `sase-bob` imports `AgentNamedLookupUnavailable`, `find_named_agent(..., include_dead=True)`, `FeatureFlag.approved_launch`, `HostCompletion`, and gateway APIs that land in `sase>=0.19.1`.

---

\## Bug

- **Location:** `sase-bob pyproject.toml dependencies (`sase>=0.18.0`)`

Install `sase-bob` against published PyPI `sase==0.18.1` (which satisfies `sase>=0.18.0`) and run `mypy` or `pytest`: `sase_api.py` fails on missing `AgentNamedLookupUnavailable`, `include_dead`, `FeatureFlag.approved_launch`, and later Epic 3–5 APIs.

Fresh non-source installs of `sase-bob` resolve an incompatible PyPI `sase` release and break typechecking and tests.

## Lineage

```mermaid
flowchart TD
    n0["sase-219: sase-bob: raise sase&gt;=0.18.0 dependency floor once sase &gt;0.18.1 publishes to PyPI [open]"]
```
