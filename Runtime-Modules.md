# Runtime Modules

Sigil Phase 1 has eight registered modules. The catalog provides descriptors, manifests, entry points, runtime requirements, and factories for Forsetti registration.

## Module Table

| Module ID | Display name | Type | Primary responsibility | Capabilities |
| --- | --- | --- | --- | --- |
| `com.ravenforge.sigil.ui` | Sigil Phase 1 Dashboard | UI | SwiftUI dashboard surface | `viewInjection` |
| `com.ravenforge.sigil.aps` | Sigil APS Gateway | Service | APS source coverage and conformance status | None |
| `com.ravenforge.sigil.aeostara` | Sigil Aeostara Gateway | Service | Aeostara platform, baseline, and health decisions | None |
| `com.ravenforge.sigil.visible-glyph` | Sigil Visible Glyph | Service | Local visible-glyph artifacts | None |
| `com.ravenforge.sigil.source-authority` | Sigil Source Authority | Service | Source hierarchy and boundary reporting | None |
| `com.ravenforge.sigil.pipeline-placeholder` | Sigil Pipeline Placeholder | Service | Unavailable final pipeline response | None |
| `com.ravenforge.sigil.privacy-security` | Sigil Privacy Security | Service | Privacy posture and secure-storage readiness | `security` |
| `com.ravenforge.sigil.diagnostics` | Sigil Diagnostics | Service | Local evidence aggregation | `diagnostics` |

## Dependency Shape

```mermaid
flowchart LR
    Core["Core Models"]
    APS["APS"]
    Aeo["Aeostara"]
    Glyph["Visible Glyph"]
    Source["Source Authority"]
    Pipe["Pipeline Placeholder"]
    Privacy["Privacy Security"]
    Diag["Diagnostics"]
    UI["UI"]
    Catalog["Module Catalog"]
    Runtime["Runtime Assembly"]

    APS --> Core
    Aeo --> Core
    Glyph --> Core
    Source --> Core
    Pipe --> Core
    Privacy --> Core
    Diag --> Core
    UI --> Core
    Catalog --> APS
    Catalog --> Aeo
    Catalog --> Glyph
    Catalog --> Source
    Catalog --> Pipe
    Catalog --> Privacy
    Catalog --> Diag
    Catalog --> UI
    Runtime --> Catalog
```

## Service Summary

### APS Gateway

Reports source-backed APS coverage and conformance. It preserves caveats rather than repairing or reinterpreting source conflicts.

### Aeostara Gateway

Reports platform accessibility, product surfaces, baseline release pin, migration provenance, and fail-closed artifact health decisions.

### Visible Glyph

Creates local deterministic visible-glyph artifacts with hidden geometry, family keys, vector paths, SVG rendering, quality reports, and validation decisions.

### Source Authority

Keeps the source hierarchy clear:

- ASH is the mathematical and ontological foundation.
- YWE is the engine authority layer.
- APS is a component for diagnostics, conformance, recovery, containment, resilience, update safety, and patch stability.
- WRW is narrative/product interpretation.
- Sigil is the iOS product interpretation layer for current status and bounded visible glyphs.

### Pipeline Placeholder

Returns explicit unavailable status for final-pipeline behavior. This prevents placeholder surfaces from being mistaken for implemented final features.

### Privacy Security

Reports local-only operation, absence of analytics/backend/personal-data network paths, and modeled secure-storage readiness.

### Diagnostics

Aggregates local evidence records into `LocalDiagnosticReport` with remote transmission disabled.
