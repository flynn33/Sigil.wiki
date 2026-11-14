# Sigil — Project Wiki

Sigil is a native, local-first iOS application for deterministic ASH/WRW identity interpretation and Sigil generation. The canonical sigil form derives from ASH cosmological mathematics.

**Current state:** version `PA.0.7.0` (build 10, pre-alpha), Phase 1 foundation — Forsetti-backed modular runtime, a three-tab native experience (Home / Records / Settings) with Create as a full-screen task and Settings hosting About and System status, source-authority gateways, bounded local diagnostic capture and export, the standard numerology and ASH/APS identity resolution, artifact-health validation over real records, real local-only encrypted persistence (AES-GCM with Keychain-backed keys), the integrity-verified canon resource layer and the readable, canon-backed PersonalCodex, the canonical ASH-derived visible glyph (a deterministic branch fan from the canonical topology, driven by the decoded ASH state through a product-owned message seam), the native input → generate → result journey with a presentation-only Flare editor and user-selected export wired to the real pipeline and the real secure store, the Package 07 integration/development-verification closeout (source-level diagnostic release exclusion, business-outcome parity, and the owner candidate/physical-validation handover), the 2026-11-13 Xcode project buildability closeout, and the 2026-11-14 end-user UI information architecture. The authorized seven-package development sequence is complete.

The repository documentation is the authoritative reference; these wiki pages are a narrative view for broader review.

## Documentation map

| Topic | Canonical repository page |
| --- | --- |
| Product plan | `docs/project-plan.md` |
| Roadmap | `docs/roadmap.md` |
| Architecture and module map | [Architecture](Architecture) · `docs/architecture.md` |
| Visible glyph engine and visual evidence | [Visible Glyph](Visible-Glyph) · `docs/visible-glyph-engine.md` |
| ASH source trace (complete 2026-11-02; corrected 2026-11-03/04) | [ASH Trace](ASH-Trace) · `docs/ash-trace/` |
| Diagnostics capability (capture, redaction, export) | `docs/diagnostics.md` |
| Identity/input treatment specification (Package 01) | `docs/design/identity-input-treatment.md` |
| Secure local storage design (Package 03) | `docs/design/secure-local-storage.md` |
| Canon and PersonalCodex design (Package 04) | `docs/design/canon-personalcodex.md` |
| ASH-derived glyph design (Package 05) | `docs/design/ash-derived-glyph.md` |
| Native experience, Flare, and export (Package 06) | `docs/design/native-experience-export.md` |
| UI information architecture (Home / Records / Settings) | `docs/design/ui-information-architecture.md` |
| Owner candidate/physical-validation handover (Package 07) | `docs/handoffs/owner-candidate-physical-validation.md` |
| System realization contracts (Package 01) | `docs/system-realization/` |
| Verification and guardrails | [Release Governance](Release-Governance) · `docs/verification.md` |
| Version policy | [Release Governance](Release-Governance) · `docs/release/version-policy.md` |
| No personal-data embedding decision | `docs/decisions/2026-10-10-no-personal-data-embedding.md` |
| Phase 1 implementation history | `docs/phase1/implementation-plan.md` |

## Standing boundaries

- Personal data is processed on device; no analytics, no app backend, no personal-data upload.
- The removed personal-data embedding requirement stays removed (not deferred); no hidden payload, encoder/decoder, or sidecar.
- Flare is presentation-only and never mutates canonical identity.
- Development builds and local verification only; candidate/distribution builds and releases are operator work.
