# Source Authority And Boundaries

Sigil preserves product and source authority boundaries. It does not collapse adjacent projects into a single implementation authority.

## Authority Stack

```mermaid
flowchart TB
    ASH["ASH Foundation"]
    YWE["YWE Engine Authority"]
    APS["APS Component Authority"]
    WRW["WRW Narrative/Product Layer"]
    Sigil["Sigil iOS Product Layer"]

    ASH --> YWE
    YWE --> APS
    YWE --> WRW
    WRW --> Sigil
    APS --> Sigil
```

## Boundary Table

| Source | Sigil interpretation | Current implementation |
| --- | --- | --- |
| ASH | Mathematical and ontological foundation | Referenced through authority status only |
| YWE | Engine authority layer | Boundary reporting only |
| APS | Component for diagnostics, conformance, recovery, containment, resilience, update safety, and patch stability | Gateway status and evidence only |
| WRW | Narrative/product interpretation layer | Authority reporting only |
| Aeostara | Separate product with platform and baseline boundaries | Gateway status and fail-closed health decisions |
| Forsetti | Sealed runtime dependency | Public module registration and runtime integration |
| Sigil | iOS product interpretation layer | Dashboard, local evidence, visible-glyph foundation |

## Guarded Rules

- Do not treat APS as the ASH Model.
- Do not repair source caveats silently.
- Do not merge Aeostara platform assumptions across macOS and iOS.
- Do not copy Forsetti internals into Sigil.
- Do not reinterpret WRW as an engine authority.
- Do not present bounded visible-glyph work as the full final pipeline.

## Evidence Flow

```mermaid
sequenceDiagram
    participant Source as Source Authority Service
    participant APS as APS Gateway
    participant Aeostara as Aeostara Gateway
    participant Runtime as Runtime Assembly
    participant Dashboard as Dashboard

    Source-->>Runtime: hierarchy and boundary status
    APS-->>Runtime: conformance status with caveats
    Aeostara-->>Runtime: platform and baseline status
    Runtime-->>Dashboard: source-backed evidence cards
```

## Current Caveat

APS source documentation has recorded path drift and one registry wording conflict. The current status records that caveat rather than overriding it. Sigil reports APS as conformant with caveats.
