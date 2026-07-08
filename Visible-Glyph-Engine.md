# Visible Glyph Engine

The visible-glyph engine is the first bounded artifact surface in Sigil. It is deterministic, local, digest-linked, and quality-gated.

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
