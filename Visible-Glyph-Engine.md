# Visible Glyph Engine

The visible-glyph engine is the first bounded artifact surface in Sigil. It is deterministic, local, digest-linked, and quality-gated.

## Mathematical Direction And Removed Payload Requirement

The [current project plan](https://github.com/flynn33/Sigil/blob/main/docs/project-plan.md) requires source-backed ASH cosmological mathematics to determine canonical form. The existing [`makeHiddenGeometry(for:)`](https://github.com/flynn33/Sigil/blob/main/Sources/RFSigilVisibleGlyph/SigilVisibleGlyphService.swift) constructs local values from profile digests, including a state labeled `local_stable_basis`. That label and digest linkage do not establish the final ASH resolver or mathematical conformance. The approved read-only source trace must map the path's outputs to governing mathematics, canonical data, and applicable binary artifacts before a formula change.

An additional personal-data carrier, encoder/decoder, or embedded-payload recovery layer is [removed, not deferred](https://github.com/flynn33/Sigil/blob/main/docs/decisions/2026-10-10-no-personal-data-embedding.md). `HiddenCanonicalGeometry`, mathematical intermediate state, structured in-process values, digest linkage, local artifact validation, and Flare isolation remain. The requirement change does not establish that a personal-payload encoder exists in the current source or authorize application-code or test removal.

## End-To-End Flow

```mermaid
flowchart TB
    Profile["Profile Input"]
    ProfileHash["Profile Digest"]
    Numerology["Numerology Vector"]
    Plane["Plane Attunement"]
    Wolf["Wolf Balance"]
    Ancestry["Ancestry Weights"]
    Hidden["Hidden Canonical Geometry"]
    Family["Family Key"]
    Paths["Visible Vector Paths"]
    Quality["Quality Report"]
    Signature["Visible Signature"]
    SVG["SVG Renderer"]
    Validation["Fail-Closed Validation"]
    Artifact["Visible Glyph Artifact"]

    Profile --> ProfileHash
    Profile --> Numerology
    ProfileHash --> Plane
    ProfileHash --> Wolf
    Profile --> Ancestry
    Numerology --> Hidden
    Plane --> Hidden
    Wolf --> Hidden
    Ancestry --> Hidden
    Hidden --> Family
    Family --> Paths
    Paths --> Quality
    Paths --> Signature
    Quality --> Validation
    Signature --> Validation
    Hidden --> Validation
    Paths --> SVG
    SVG --> Artifact
    Validation --> Artifact
```

## Canonical Data Layers

| Layer | Purpose |
| --- | --- |
| Profile input | Deterministic source fields for local derivation |
| Hidden canonical geometry | Digest-linked hidden structure and semantic anchors |
| Family key | Reduced visible-routing key |
| Visible canonical sigil | Vector paths, motif map, signature, style metadata, quality report |
| Presentation sidecar | Palette, glow, and background choices that do not mutate canonical data |

## Quality Logic

```mermaid
stateDiagram-v2
    [*] --> BuildCandidate
    BuildCandidate --> SegmentBudget
    SegmentBudget --> Reject: below 10 or above 14
    SegmentBudget --> CrossingBudget: 10...14
    CrossingBudget --> Reject: major crossings above 3
    CrossingBudget --> DuplicateDensity: within budget
    DuplicateDensity --> Reject: excessive duplicate paths
    DuplicateDensity --> ScoreThresholds: acceptable density
    ScoreThresholds --> Reject: score below threshold
    ScoreThresholds --> Pass: structure, spacing, silhouette pass
    Reject --> NextCandidate
    NextCandidate --> BuildCandidate
    Pass --> [*]
```

## Validation Rules

An artifact passes only when:

- visible profile digest equals hidden profile hash
- visible geometry digest equals hidden canonical geometry digest
- quality report passed

Any mismatch returns a blocked health decision with mutation disallowed and operator review required.

## Collision Handling

The service accepts an optional set of existing visible signature hashes. If a candidate collides, candidate selection advances deterministically. The current candidate search window is 64.

## Visual Evidence

See [[Visual Evidence]] for SVG fixtures and signature summaries.

## Current Fixture Summary

| Fixture | Segments | Major crossings | Candidate |
| --- | ---: | ---: | ---: |
| `golden_mortal_a` | 11 | 2 | 0 |
| `golden_mortal_b` | 12 | 3 | 0 |
| `golden_mortal_c` | 12 | 3 | 0 |
| `golden_mortal_d` | 12 | 2 | 0 |

## Non-Goals

The visible-glyph engine does not implement final exports, a visual editor, lore text, celestial naming, full identity interpretation, remote synchronization, or personal-data transmission.
