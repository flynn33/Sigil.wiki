# Architecture and Module Map

Sigil consumes Forsetti as a sealed runtime dependency and keeps application-owned modules separate from it. The runtime composes eight registered modules (one UI module, seven service modules) through public Forsetti module registration.

## Module map

| Module | Role | Capability posture |
| --- | --- | --- |
| `RFSigilUIModule` | SwiftUI Phase 1 dashboard (only UI module) | View injection only |
| `RFSigilAPSIntegration` | APS evidence and conformance gateway | No network, telemetry, or API capability |
| `RFSigilAeostaraIntegration` | Aeostara platform/baseline gateway and artifact-health validation | No network, telemetry, or API capability |
| `RFSigilVisibleGlyph` | Local visible-glyph artifact service | No network, telemetry, or API capability |
| `RFSigilSourceAuthority` | Source hierarchy and boundary reporting | No network, telemetry, or API capability |
| `RFSigilPipelinePlaceholder` | Explicit unavailable pipeline response | No network, telemetry, or API capability |
| `RFSigilPrivacySecurity` | Local-first privacy status and real local-only encrypted persistence (AES-GCM, Keychain-backed keys) | Security capability only |
| `RFSigilDiagnostics` | Bounded diagnostic capture, redaction, correlated incidents, paired JSON/Markdown export | Development and release profiles behind one contract ([docs](https://github.com/flynn33/Sigil/blob/main/docs/diagnostics.md)) |

Shared status, evidence, and artifact types live in `RFSigilCoreModels`; `RFSigilForsettiModules` owns the module catalog (descriptors, manifests, schema `1.1`, capability declarations, registration); `RFSigilRuntime` composes the services; `SigilApp` is the app shell.

## Composition summary

1. APS gateway reports source coverage and conformance status.
2. Aeostara gateway reports platform accessibility, baseline pinning, and fail-closed health decisions.
3. Visible-glyph service resolves the source-backed identity (numerology, nine-bit ASH state/orbit/classification, wolf balance) and reports bounded deterministic artifact capability; it instruments the resolution as the tracked operation `sigil.identity.resolve` through the diagnostic collector.
4. Source authority service preserves ASH, YWE, APS, WRW, and Sigil layer boundaries.
5. Pipeline placeholder states the final pipeline is unavailable.
6. Privacy/security service reports the local-only posture.
7. The diagnostic collector captures bounded redacted evidence, correlates failures into incidents, and supports paired export (profile selected at composition).
8. The dashboard renders the composed status through the single UI module.

## Forsetti boundary

Sigil uses public Forsetti APIs only (`ModuleDescriptor`, `ModuleManifest`, `ModuleRegistry`, `ForsettiRuntime`, capability declarations, UI contribution descriptors). Forsetti internals are never copied, forked, or patched inside Sigil. The Forsetti dependency is pinned to an immutable revision declared in `Package.swift`.

## Identity layer status (ASH source trace)

Package 02 (published 2026-11-04 at `PA.0.2.0` / build 3) implemented the source-backed identity layer, resolving the digest-derived substitution the trace had identified: the standard numerology bridge and the ASH state/orbit/classification resolution (finite nine-bit `F2^9` state in the APS native convention, the exact 16-member `[9,4,4]` codeword set, 32 orbits, the named `sigil-profile-adapter.v1` seam, the `b6 <-> b7` coordinate involution, and wolf balance). The four unresolved topics were resolved in the Package 01 planning pass as documented product-owned design decisions (`docs/design/identity-input-treatment.md`), with the required system realization contracts in `docs/system-realization/`. The final mathematical glyph materialization (Package 05) and the draft (not accepted) smallest next change remain recorded in [ASH Trace](ASH-Trace) and `docs/ash-trace/` in the repository.

## Artifact health and storage status (Package 03)

Package 03 (published 2026-11-05 at `PA.0.3.0` / build 4) delivered artifact-health validation and real encrypted local persistence. A product-owned, non-destructive Aeostara artifact-health validator applies the base lifecycle to the real artifact (fail-closed, pure, recovering only metadata derivable from intact authoritative content, covering all five failure kinds). Real local-only encrypted persistence stores sensitive records as versioned AES-GCM envelopes (CryptoKit) with Keychain-backed keys stored separately from ciphertext, atomic replacement preserving the last-verified record, and no CloudKit/sync/upload. A truthful runtime facade reports a failed save as a failure, never a success, with redacted diagnostics and a `secure-persistence` dashboard card. Design: [`docs/design/secure-local-storage.md`](https://github.com/flynn33/Sigil/blob/main/docs/design/secure-local-storage.md).

## Canon and PersonalCodex status (Package 04)

Package 04 (published 2026-11-06 at `PA.0.4.0` / build 5) added two application-owned framework targets consumed by `RFSigilRuntime`. They are build targets the runtime composes directly; they are **not** new registered Forsetti modules, so the registered module count remains eight (one UI, seven service). `RFSigilCanon` is an integrity-verified canon resource layer: a fail-closed loader that decodes the manifest provenance registry, re-hashes each shipped `resource-raw` source against the manifest SHA-256, decodes the raw resources into typed models, and structurally validates the required tables, with a stable provenance digest over the source registry. `RFSigilPersonalCodex` holds the deterministic celestial naming engine and the readable, canon-backed PersonalCodex record (twelve user-facing sections, an acyclic digest, wolf balance under both rules with the divergence explicit, an explicitly incomplete Sigil Reading pending Package 05, and redacted-by-construction diagnostics driving a pure `personalcodex` dashboard card). Design: [`docs/design/canon-personalcodex.md`](https://github.com/flynn33/Sigil/blob/main/docs/design/canon-personalcodex.md).

Full detail: [`docs/architecture.md`](https://github.com/flynn33/Sigil/blob/main/docs/architecture.md).
