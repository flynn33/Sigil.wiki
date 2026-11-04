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
| `golden_mortal_a` | `d1c449480681` | `325751febea0` | 11 | 2 | 0 |
| `golden_mortal_b` | `a30f0637d20e` | `0fa74b57db6f` | 12 | 3 | 0 |
| `golden_mortal_c` | `fe6ad030656d` | `3a3164751a4f` | 12 | 3 | 0 |
| `golden_mortal_d` | `1f83673aa6ff` | `17ea3da2c04c` | 12 | 2 | 0 |

Fixture SVGs and the snapshot summary live in `ProjectEvidence/visible-glyph-snapshots/` in the repository.

## Removed payload requirement

An additional personal-data carrier, encoder/decoder, or payload-recovery layer is **not** required (decision `SIGIL-DEC-2026-10-10-NO-EMBEDDING`). "Payload" in engine documentation means structured in-process values. Hidden geometry, digest linkage, mathematical transforms, and Flare isolation remain.

The completed ASH source trace (`SIGIL-DEC-2026-10-09-ASH-TRACE`) records the behavior above as a bounded local digest-derived foundation: the identity-bearing intermediates are evidenced local substitutions relative to the governing ASH mathematics, whose canonical form the product direction requires. The results and the draft (not accepted) smallest next change are in [ASH Trace](ASH-Trace) and `docs/ash-trace/` in the repository. Package 01 (published 2026-11-04) added the identity/input treatment specification (`docs/design/identity-input-treatment.md`) and the system realization contracts (`docs/system-realization/`) that govern that future implementation; the engine behavior described above is unchanged in this phase.

Full detail: [`docs/visible-glyph-engine.md`](https://github.com/flynn33/Sigil/blob/main/docs/visible-glyph-engine.md) · [decision record](https://github.com/flynn33/Sigil/blob/main/docs/decisions/2026-10-10-no-personal-data-embedding.md).
