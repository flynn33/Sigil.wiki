# Visible Glyph Engine and Visual Evidence

`RFSigilVisibleGlyph` is a bounded local foundation: deterministic SVG-backed visible sigils from profile input, with canonical identity data, visible path data, and presentation styling kept separate. It is not the final identity pipeline.

## Flow summary

`SigilProfileInput` → profile digest → hidden canonical geometry → family key → branch message (reference-to-APS seam) → candidate visible branch fan (10–14 segments) → quality gate (structure, spacing, silhouette, real crossings) → signature + SVG → fail-closed validation (`AeostaraHealthDecision`) → artifact.

- Collision handling advances deterministically through a 64-candidate window.
- Validation fails closed on digest or quality mismatch (blocked status, no mutation without backup/verification/operator review).
- `SigilFlarePresentation` carries presentation-only style metadata and never changes canonical digests or vector paths.

## Golden fixture evidence

| Fixture | Signature prefix | Path signature prefix | Segments | Major crossings | Candidate |
| --- | --- | ---: | ---: | ---: | ---: |
| `golden_mortal_a` | `1cf26d22b82e` | `a7c973a0ef71` | 12 | 2 | 0 |
| `golden_mortal_b` | `835471e71307` | `e500a2809e2e` | 11 | 0 | 0 |
| `golden_mortal_c` | `e3aecce2833b` | `b45fba8df834` | 13 | 1 | 0 |
| `golden_mortal_d` | `456298db40d6` | `92aa07a406c0` | 10 | 0 | 0 |

The prefixes and counts above are fresh 2026-11-06 values under the Package 05 branch-derived geometry (`PA.0.5.0` / build 6); the visible-side signatures and counts differ from the pre-Package-05 renderer, while the canonical (hidden) geometry is unchanged by Package 05 by design.

Fixture SVGs and the snapshot summary live in `ProjectEvidence/visible-glyph-snapshots/` in the repository.

## Removed payload requirement

An additional personal-data carrier, encoder/decoder, or payload-recovery layer is **not** required (decision `SIGIL-DEC-2026-10-10-NO-EMBEDDING`). "Payload" in engine documentation means structured in-process values. Hidden geometry, digest linkage, mathematical transforms, and Flare isolation remain.

Package 02 (published 2026-11-04 at `PA.0.2.0` / build 3) implemented the source-backed identity pipeline over this bounded service: the standard numerology bridge, the finite nine-bit `F2^9` ASH state in the APS native convention, the exact 16-member `[9,4,4]` codeword set, orbit and classification, the named `sigil-profile-adapter.v1` seam, the `b6 <-> b7` coordinate involution, and wolf balance — all under `algorithmIdentity = sigil-identity-pipeline.v1`. The four golden-profile states are orbit members (none is a codeword). The canonical ASH-derived glyph was delivered in Package 05 (2026-11-06 at `PA.0.5.0` / build 6): the visible vector paths are now a deterministic, source-backed branch fan projected from the integrity-verified canonical topology, driven by the decoded ASH state through a product-owned reference-to-APS message seam; the temporary digest-parameterized renderer is gone and a missing message or an out-of-budget fan fails closed. The Package 05 design rationale is in `docs/design/ash-derived-glyph.md`, and the completed ASH source trace ([ASH Trace](ASH-Trace), `docs/ash-trace/`), the Package 01 identity/input treatment specification (`docs/design/identity-input-treatment.md`), and the system realization contracts (`docs/system-realization/`) remain the governing references.

Full detail: [`docs/visible-glyph-engine.md`](https://github.com/flynn33/Sigil/blob/main/docs/visible-glyph-engine.md) · [decision record](https://github.com/flynn33/Sigil/blob/main/docs/decisions/2026-10-10-no-personal-data-embedding.md).
