# ASH Source Trace

The approved read-only ASH source trace (`SIGIL-DEC-2026-10-09-ASH-TRACE`, amended by `SIGIL-DEC-2026-10-10-NO-EMBEDDING`) is complete, and its results are recorded in the repository. The trace follows the current visible-sigil generator — from `SigilProfileInput` through digesting, hidden geometry, family key, vector paths, quality gate, artifact validation, and Flare — into the governing ASH mathematics, canonical data, and referenced binary artifacts.

**Source baseline examined:** `53ba4895cdea2cb5d9188c369e1f980a2580067` · **Published results:** commit [`bc277ea`](https://github.com/flynn33/Sigil/commit/bc277ea05239398d58e70b76ad318de2765148d3) on `main`

## Authoritative deliverables (repository)

- [Source-to-output map](https://github.com/flynn33/Sigil/blob/bc277ea05239398d58e70b76ad318de2765148d3/docs/ash-trace/source-to-output-map.md)
- [Trace ledger (34 rows)](https://github.com/flynn33/Sigil/blob/bc277ea05239398d58e70b76ad318de2765148d3/docs/ash-trace/trace-ledger.json)
- [Findings and smallest next change (draft / not accepted)](https://github.com/flynn33/Sigil/blob/bc277ea05239398d58e70b76ad318de2765148d3/docs/ash-trace/findings-and-next-change.md)
- [Verification cases](https://github.com/flynn33/Sigil/blob/bc277ea05239398d58e70b76ad318de2765148d3/docs/ash-trace/verification-cases.md)
- [Continuation handoff](https://github.com/flynn33/Sigil/blob/bc277ea05239398d58e70b76ad318de2765148d3/docs/handoffs/ash-trace.md)

## Headline results

- **14 relationships supported** — determinism, digest integrity, fail-closed validation, Flare immutability, privacy posture, runtime integration, quality gates, canonical serialization, and the verified absence of any embedding machinery.
- **16 evidenced local substitutions** — the identity layer (ASH state, orbit class, plane vector, wolf balance, ancestry, celestial basis, anchors, edges, candidates, vector paths) and several numerology/input treatments derive locally from profile digests rather than from the cited governing behavior.
- **4 unresolved owner decisions**, each with recorded retrieval evidence — weekday role, location/geocoding scope, parents' birth-order rule, and master-number policy. An additional material source conflict (ASH-Model 8+1 parity structure versus APS full-9D realignment) is recorded with both citations and is not resolved by the trace.

## Post-trace corrections and follow-on design work (Package 01, 2026-11-03/04)

The Package 01 remediation record (owner decision `SIGIL-DEC-2026-11-03-AUTONOMOUS-SEQUENCE`) corrected and extended the trace record and published the follow-on design work, at commit [`06e173a`](https://github.com/flynn33/Sigil/commit/06e173aadc4a928c04a2b02a3d880dfc33ffb0f2):

- **Codeword tables (R-01):** the serialized ASH-Model and APS codeword tables are not identical; they agree exactly under a documented final-two-coordinate swap (one-based `x8 = 0` versus zero-based `b8 = 0`), and the 8+1 versus full-9D framing is reconciled as a domain distinction (the reference application's 256-state integrity subset inside the 512-state `F2^9` universe versus the APS R1 model).
- **Topology and grammar (R-03):** the semantic branch tree (121 nodes / 81 leaves) is separated from the independent rendering L-system (625 forward symbols at depth 4); neither count is an invented visible-glyph invariant.
- **Baseline identity (R-04):** the 39-character baseline hash was a transcription error; the corrected 40-character Git identity is `53ba4895cdea2cb5d91888c369e1f980a2580067`.
- **Dashboard text (R-06):** the stale module-count text recorded in F-10 is fixed; dashboard status now derives the counts from registration/catalog (1 UI, 7 service modules) and the APS card states recorded conformance evidence.
- **Follow-on design work:** the identity/input treatment specification (`docs/design/identity-input-treatment.md`) resolves the four recorded decision topics as documented product-owned design decisions, and the system realization contracts (`docs/system-realization/`) validate the required pre-dependency contracts.

The corrections are recorded in the trace ledger (`corrections_2026_11_03` field) and in the findings document; the historical trace text is preserved.

## Follow-on implementation (Package 05, 2026-11-06)

The trace's findings (the draft, not-accepted smallest next change) were realized as the Package 05 ASH-derived canonical glyph, published 2026-11-06 at `PA.0.5.0` / build 6: the visible vector paths are now a deterministic, source-backed branch fan projected from the integrity-verified canonical topology, driven by the decoded ASH state through a product-owned reference-to-APS message seam. The read-only trace itself changed no source; the implementation followed the recorded evidence and the owner's 2026-11-03 decision. Design rationale: [`docs/design/ash-derived-glyph.md`](https://github.com/flynn33/Sigil/blob/main/docs/design/ash-derived-glyph.md).

## What the trace does not do

- It changes no application source, tests, dependencies, versions, or native project configuration.
- It selects or approves no formula: the smallest proposed next change is marked **draft / not accepted**, and the recorded owner decisions are its prerequisites.
- It does not reinstate the removed personal-data embedding requirement; the trace verified that no payload machinery exists in source.
- It does not start future roadmap workstreams.

## Verification

Fresh 2026-11-02 runs at the examined baseline: 22/22 iOS-simulator tests passed; Debug iOS-simulator build `BUILD SUCCEEDED` with 0 errors and 0 project-code warnings; repository guardrails, version guard, attribution guard, guard unit tests, and the verification wrapper all passed. Raw logs are kept outside the repository and cited by measured SHA-256 in the ledger.

Fresh 2026-11-04 run at `PA.0.1.1` (build 2): 33/33 Swift package tests and 33/33 iOS-simulator tests; Debug iOS-simulator build `BUILD SUCCEEDED` with 0 errors and 0 project-code warnings; strict project guardrails, version guard, attribution guard, and guard unit tests all passed. See `docs/verification.md` in the repository.

See [Release Governance](Release-Governance) for the standing verification standard and [Visible Glyph](Visible-Glyph) for the current engine behavior.
