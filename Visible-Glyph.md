# Visible Glyph Engine and Visual Evidence

`RFSigilVisibleGlyph` is a bounded local foundation: deterministic SVG-backed visible sigils from profile input, with canonical identity data, visible path data, and presentation styling kept separate. It is not the final identity pipeline.

## Flow summary

`SigilProfileInput` → profile digest → hidden canonical geometry → family key → candidate visible paths (≤14 segments) → quality gate (structure, spacing, silhouette, crossings) → signature + SVG → fail-closed validation (`AeostaraHealthDecision`) → artifact.

- Collision handling advances deterministically through a 64-candidate window.
- Validation fails closed on digest or quality mismatch (blocked status, no mutation without backup/verification/operator review).
- `SigilFlarePresentation` carries presentation-only style metadata and never changes canonical digests or vector paths.

## Golden fixture evidence

| Fixture | Signature prefix | Path signature prefix | Segments | Major crossings | Candidate |
| --- | --- | ---: | ---: | ---: | ---: |
| `golden_mortal_a` | `e38d4ad28741` | `6dbb7aa5162e` | 13 | 2 | 0 |
| `golden_mortal_b` | `518e517d7aff` | `0d976a83a569` | 14 | 3 | 0 |
| `golden_mortal_c` | `60bfa9395601` | `d0198f4e3a19` | 13 | 3 | 0 |
| `golden_mortal_d` | `441d655e515a` | `cf2491ac4bc3` | 11 | 2 | 0 |

Fixture SVGs and the snapshot summary live in `ProjectEvidence/visible-glyph-snapshots/` in the repository.

## Removed payload requirement

An additional personal-data carrier, encoder/decoder, or payload-recovery layer is **not** required (decision `SIGIL-DEC-2026-10-10-NO-EMBEDDING`). "Payload" in engine documentation means structured in-process values. Hidden geometry, digest linkage, mathematical transforms, and Flare isolation remain.

Package 02 (published 2026-11-04 at `PA.0.2.0` / build 3) implemented the source-backed identity pipeline over this bounded service: the standard numerology bridge, the finite nine-bit `F2^9` ASH state in the APS native convention, the exact 16-member `[9,4,4]` codeword set, orbit and classification, the named `sigil-profile-adapter.v1` seam, the `b6 <-> b7` coordinate involution, and wolf balance — all under `algorithmIdentity = sigil-identity-pipeline.v1`. The four golden-profile states are orbit members (none is a codeword). The final mathematical glyph materialization remains pending (Package 05); the visible renderer is a temporary stand-in. The completed ASH source trace ([ASH Trace](ASH-Trace), `docs/ash-trace/`), the Package 01 identity/input treatment specification (`docs/design/identity-input-treatment.md`), and the system realization contracts (`docs/system-realization/`) remain the governing references.

Full detail: [`docs/visible-glyph-engine.md`](https://github.com/flynn33/Sigil/blob/main/docs/visible-glyph-engine.md) · [decision record](https://github.com/flynn33/Sigil/blob/main/docs/decisions/2026-10-10-no-personal-data-embedding.md).
