# Architecture and Module Map

Sigil consumes Forsetti as a sealed runtime dependency and keeps application-owned modules separate from it. The runtime composes eight registered modules (one UI module, seven service modules) through public Forsetti module registration.

## Module map

| Module | Role | Capability posture |
| --- | --- | --- |
| `RFSigilUIModule` | SwiftUI Phase 1 dashboard (only UI module) | View injection only |
| `RFSigilAPSIntegration` | APS evidence and conformance gateway | No network, telemetry, or API capability |
| `RFSigilAeostaraIntegration` | Aeostara platform and baseline gateway | No network, telemetry, or API capability |
| `RFSigilVisibleGlyph` | Local visible-glyph artifact service | No network, telemetry, or API capability |
| `RFSigilSourceAuthority` | Source hierarchy and boundary reporting | No network, telemetry, or API capability |
| `RFSigilPipelinePlaceholder` | Explicit unavailable pipeline response | No network, telemetry, or API capability |
| `RFSigilPrivacySecurity` | Local-first privacy status | Security capability only |
| `RFSigilDiagnostics` | Bounded diagnostic capture, redaction, correlated incidents, paired JSON/Markdown export | Development and release profiles behind one contract ([docs](https://github.com/flynn33/Sigil/blob/main/docs/diagnostics.md)) |

Shared status, evidence, and artifact types live in `RFSigilCoreModels`; `RFSigilForsettiModules` owns the module catalog (descriptors, manifests, schema `1.1`, capability declarations, registration); `RFSigilRuntime` composes the services; `SigilApp` is the app shell.

## Composition summary

1. APS gateway reports source coverage and conformance status.
2. Aeostara gateway reports platform accessibility, baseline pinning, and fail-closed health decisions.
3. Visible-glyph service reports bounded deterministic artifact capability.
4. Source authority service preserves ASH, YWE, APS, WRW, and Sigil layer boundaries.
5. Pipeline placeholder states the final pipeline is unavailable.
6. Privacy/security service reports the local-only posture.
7. The diagnostic collector captures bounded redacted evidence, correlates failures into incidents, and supports paired export (profile selected at composition).
8. The dashboard renders the composed status through the single UI module.

## Forsetti boundary

Sigil uses public Forsetti APIs only (`ModuleDescriptor`, `ModuleManifest`, `ModuleRegistry`, `ForsettiRuntime`, capability declarations, UI contribution descriptors). Forsetti internals are never copied, forked, or patched inside Sigil. The Forsetti dependency is pinned to an immutable revision declared in `Package.swift`.

## Identity layer status (ASH source trace)

The completed ASH source trace records the current identity layer — state, orbit class, plane vector, wolf balance, ancestry, celestial basis, anchors, edges, candidates, vector paths — as local digest-derived substitutions relative to the governing ASH mathematics, while the product direction requires the canonical form to derive from that mathematics. The four unresolved topics were resolved in the Package 01 planning pass as documented product-owned design decisions (`docs/design/identity-input-treatment.md`), with the required system realization contracts in `docs/system-realization/`; the draft (not accepted) smallest next change remains recorded in [ASH Trace](ASH-Trace) and `docs/ash-trace/` in the repository.

Full detail: [`docs/architecture.md`](https://github.com/flynn33/Sigil/blob/main/docs/architecture.md).
