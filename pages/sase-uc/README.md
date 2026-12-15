# Bead: sase-uc — Add supported sidecar-ref keys to the public config schema

[Bead Pages](../README.md) / sase-uc

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-u6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-u6.land.md) · **Size:** medium
**Created:** 2026-08-26 13:04:08 EDT · **Closed:** 2026-09-18 12:14:03 EDT

## Description

PROPOSED BY the sase-u6 epic plan phase resolve, which explicitly left this pre-existing gap out of phase scope. KNOWN_REF_CONFIG_KEYS accepts capabilities, relations, grouping, and xprompt in provider ref specs, but definitions.sidecarRef has additionalProperties false and omits all four properties. Add schema definitions matching the shipped contracts and tests proving valid supported specs are accepted while malformed declarations remain rejected.

---

\## Bug

- **Location:** `src/sase/config/sase.schema.json:77`

Compare KNOWN_REF_CONFIG_KEYS in src/sase/_sidecar_ref_constants.py with definitions.sidecarRef.properties in src/sase/config/sase.schema.json; capabilities, relations, grouping, and xprompt are accepted by runtime code but rejected by Draft7Validator because sidecarRef sets additionalProperties false.

Editor completion and Config Center schema fidelity reject or hide valid provider ref configuration even though runtime supports it.

## Lineage

```mermaid
flowchart TD
    n0["sase-uc: Add supported sidecar-ref keys to the public config schema [closed]"]
```
