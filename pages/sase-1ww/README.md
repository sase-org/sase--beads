# Bead: sase-1ww — plugins.md says sase-telegram has no entry points, but it registers a sase\_config layer

[Bead Pages](../README.md) / sase-1ww

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1wv.land` · **Size:** small
**Created:** 2026-12-08 20:36:36 EST

## Description

\## Bug

- **Location:** `docs/reference/integrations/plugins.md (Available Plugin Packages, sase-telegram row)`

`docs/reference/integrations/plugins.md` "Available Plugin Packages" (line ~55) lists the `sase-telegram` entry points as "CLI scripts (not pluggy entry points)". But sase-telegram's `pyproject.toml` has registered a `sase_config` entry point since sase-telegram 2f76876 (2026-09-18, "feat(receiver): register service-host proc"). Reproduce on master 4cb2ec9d0c: `sase config layers | grep -i telegram` prints `--- plugin:sase_telegram [loaded] ---` (it contributes `service`), and `sase plugin list -j` reports `sase_config` for telegram.

Fix: add `sase_config: sase_telegram` to that table row and say it is still not a pluggy hook provider (job scripts plus a config layer). Docs-only change; follow the docs_writing memory note.

Proposed by sase-1wv.6 (PROPOSED FOLLOW-UP #1, 2026-12-08) while verifying the plugin taxonomy for the SASE blog zettel everything_is_a_plugin; triaged by sase-1wv.land.


Readers of the plugin reference get the wrong taxonomy: sase-telegram looks like a pure job-script companion when it also contributes a config layer, so anyone debugging `service` config from Telegram (or writing about the plugin architecture) is misled. Low severity, docs only.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ww: plugins.md says sase-telegram has no entry points, but it registers a sase_config layer [ready]"]
```
