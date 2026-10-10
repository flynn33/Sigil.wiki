# Architecture

Sigil is organized as a small native Apple-platform runtime with strict module ownership. The app shell is intentionally thin. Services own evidence, status, and bounded artifact logic. The UI consumes prepared dashboard state and does not own product authority rules.

## Current Implementation And Product Direction

This page describes the implemented Phase 1 foundation. The [current project plan](https://github.com/flynn33/Sigil/blob/main/docs/project-plan.md) and [roadmap](https://github.com/flynn33/Sigil/blob/main/docs/roadmap.md) describe remaining identity, PersonalCodex, storage, editor, and export work. The next approved investigation traces the existing glyph path to governing ASH mathematics before a formula change. It does not mandate replacement of Forsetti or a rewrite of upstream systems.

The additional personal-payload embedding/recovery requirement is [removed](https://github.com/flynn33/Sigil/blob/main/docs/decisions/2026-10-10-no-personal-data-embedding.md). Internal mathematical geometry, canonical state, integrity checks, validation, and presentation-only Flare remain distinct responsibilities. PersonalCodex remains a separate planned local record; it is not a payload the glyph must carry.

## Layer Map

```mermaid
flowchart TB
    subgraph AppLayer["Application Layer"]
        App["SigilApp"]
        UI["RFSigilUIModule"]
    end

    subgraph RuntimeLayer["Runtime Layer"]
        Assembly["RFSigilRuntime"]
        Catalog["RFSigilForsettiModules"]
        Forsetti["ForsettiCore"]
    end

    subgraph ServiceLayer["Service Layer"]
        APS["APS Gateway"]
        Aeo["Aeostara Gateway"]
        Glyph["Visible Glyph"]
        Source["Source Authority"]
        Placeholder["Pipeline Placeholder"]
        Privacy["Privacy Security"]
        Diagnostics["Diagnostics"]
    end

    subgraph CoreLayer["Shared Core"]
        Core["RFSigilCoreModels"]
    end

    App --> UI
    App --> Assembly
    Assembly --> Catalog
    Catalog --> Forsetti
    Assembly --> APS
    Assembly --> Aeo
    Assembly --> Glyph
    Assembly --> Source
    Assembly --> Placeholder
    Assembly --> Privacy
    Assembly --> Diagnostics
    UI --> Core
    APS --> Core
    Aeo --> Core
    Glyph --> Core
    Source --> Core
    Placeholder --> Core
    Privacy --> Core
    Diagnostics --> Core
```

## Ownership Rules

| Layer | Owns | Must not own |
| --- | --- | --- |
| App | Launch and composition | Domain logic |
| UI module | Dashboard rendering | Source authority, privacy policy, artifact generation |
| Runtime assembly | Service composition and dashboard state | Service internals |
| Module catalog | Forsetti descriptors, manifests, factories | Product behavior |
| Service modules | Bounded status or artifact responsibilities | Primary UI |
| Core models | Shared value types | Business decisions |

## Runtime Sequence

```mermaid
sequenceDiagram
    participant App as SigilApp
    participant Runtime as Runtime Assembly
    participant Catalog as Module Catalog
    participant Services as Service Modules
    participant Diagnostics as Local Diagnostics
    participant UI as Dashboard

    App->>Runtime: initialize
    Runtime->>Catalog: register modules
    Catalog-->>Runtime: descriptors and manifests
    Runtime->>Services: request status surfaces
    Services-->>Runtime: status and evidence
    Runtime->>Diagnostics: aggregate evidence locally
    Diagnostics-->>Runtime: report with remote transmission disabled
    Runtime-->>UI: dashboard state
```

## Public Runtime Registration

The catalog registers public Forsetti modules with schema `1.1` manifests. The allowed capabilities are limited to:

- `viewInjection`
- `security`
- `diagnostics`

Service modules for APS, Aeostara, visible glyph, source authority, and pipeline placeholder request no network, telemetry, or API capabilities.

## Dashboard Composition

The dashboard currently includes cards for:

1. Forsetti Runtime
2. APS Gateway
3. Aeostara Gateway
4. Visible Glyph
5. YWE / WRW Authority
6. Pipeline Placeholder
7. Privacy / Security

Each card is backed by shared status and evidence models rather than ad hoc UI text.

## Architectural Commitments

- One primary UI module.
- Services stay separate from UI.
- Forsetti remains a sealed external runtime dependency.
- Source authority boundaries remain explicit.
- Diagnostics remain local.
- The visible-glyph foundation remains bounded and distinct from the final identity pipeline.
