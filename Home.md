# Sigil Wiki

Sigil is a native Apple-platform project in pre-alpha. The current implementation is the Phase 1 foundation: a Forsetti-backed modular runtime, one SwiftUI dashboard module, source-authority gateways, local-only diagnostics, privacy guardrails, and a bounded deterministic visible-glyph service.

## Project State

| Area | Current state |
| --- | --- |
| Version | `PA.0.1.0` |
| Stage | Pre-alpha |
| Primary app surface | iOS dashboard |
| Runtime pattern | Public Forsetti module registration |
| UI ownership | Exactly one SwiftUI UI module |
| Service modules | APS, Aeostara, visible glyph, source authority, pipeline placeholder, privacy/security, diagnostics |
| Visible glyphs | Deterministic local foundation with digest linkage and quality gates |
| Privacy posture | No analytics SDK, backend endpoint, or personal-data network client |

## System Overview

```mermaid
flowchart TB
    App["SigilApp"]
    Dashboard["Phase 1 Dashboard"]
    Runtime["Runtime Assembly"]
    Registry["Forsetti Module Registry"]
    Status["Status And Evidence Layer"]
    Glyph["Visible Glyph Engine"]
    Guardrails["Project Guardrails"]

    App --> Dashboard
    Dashboard --> Runtime
    Runtime --> Registry
    Runtime --> Status
    Runtime --> Glyph
    Status --> Guardrails
    Glyph --> Guardrails
```

## Wiki Index

- [[Architecture]]
- [[Runtime Modules]]
- [[Visible Glyph Engine]]
- [[Source Authority And Boundaries]]
- [[Privacy Security And Guardrails]]
- [[Verification And Release Governance]]
- [[Visual Evidence]]

## Phase 1 Boundary

Sigil currently implements the foundation and visible-glyph artifact service only. The full identity pipeline, standard numerology calculation, celestial name generation, WRW lore generation, personal artifact package generation, Sigil Flare export/editor workflows, final export bundles, analytics, backend upload, and personal-data network flows are intentionally unavailable.

## Review Path

Start with [[Architecture]] for the system shape, then read [[Visible Glyph Engine]] for artifact logic, [[Privacy Security And Guardrails]] for enforcement, and [[Verification And Release Governance]] for release discipline.
