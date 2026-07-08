# Visual Evidence

The visible-glyph foundation includes rendered SVG fixtures for four golden profiles. These artifacts are evidence for deterministic path synthesis, quality gates, digest linkage, and renderer output.

## Rendered Fixtures

| Fixture | Full | Thumbnail |
| --- | --- | --- |
| `golden_mortal_a` | ![golden_mortal_a full](assets/glyphs/golden_mortal_a-full.svg) | ![golden_mortal_a thumbnail](assets/glyphs/golden_mortal_a-thumbnail.svg) |
| `golden_mortal_b` | ![golden_mortal_b full](assets/glyphs/golden_mortal_b-full.svg) | ![golden_mortal_b thumbnail](assets/glyphs/golden_mortal_b-thumbnail.svg) |
| `golden_mortal_c` | ![golden_mortal_c full](assets/glyphs/golden_mortal_c-full.svg) | ![golden_mortal_c thumbnail](assets/glyphs/golden_mortal_c-thumbnail.svg) |
| `golden_mortal_d` | ![golden_mortal_d full](assets/glyphs/golden_mortal_d-full.svg) | ![golden_mortal_d thumbnail](assets/glyphs/golden_mortal_d-thumbnail.svg) |

## Fixture Metrics

| Fixture | Visible signature prefix | Path signature prefix | Segments | Major crossings | Candidate |
| --- | --- | --- | ---: | ---: | ---: |
| `golden_mortal_a` | `d1c449480681` | `325751febea0` | 11 | 2 | 0 |
| `golden_mortal_b` | `a30f0637d20e` | `0fa74b57db6f` | 12 | 3 | 0 |
| `golden_mortal_c` | `fe6ad030656d` | `3a3164751a4f` | 12 | 3 | 0 |
| `golden_mortal_d` | `1f83673aa6ff` | `17ea3da2c04c` | 12 | 2 | 0 |

## Visual Contract

```mermaid
flowchart LR
    Hidden["Hidden canonical geometry"]
    Digest["Digest linkage"]
    Paths["Visible vector paths"]
    Quality["Quality report"]
    SVG["SVG renderer"]
    Fixture["Fixture evidence"]

    Hidden --> Digest
    Digest --> Paths
    Paths --> Quality
    Quality --> SVG
    SVG --> Fixture
```

The SVG renderer writes a `viewBox` of `0 0 100 100`, keeps paths unfilled, uses rounded joins and caps, and stores the visible signature as document metadata.
