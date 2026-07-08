# Verification And Release Governance

Sigil uses local verification plus GitHub Actions to keep repository state auditable.

## Version Scheme

```text
STAGE.major.feature.patch
```

| Stage | Meaning |
| --- | --- |
| `PA` | Pre-alpha |
| `A` | Alpha |
| `R` | Release |

Current version: `PA.0.1.0`

## Changelog Rule

`CHANGELOG.md` must include a heading matching `VERSION`. Every material repository change must update the changelog.

## Required Local Commands

```bash
bash scripts/verify-sigil-guardrails.sh
swift test
python3 scripts/attribution_guard.py --branch "$(git branch --show-current)" --repo-root .
python3 scripts/version_guard.py --repo-root .
```

## Test Coverage Map

```mermaid
mindmap
  root((Sigil Verification))
    Swift Tests
      Dashboard status
      Forsetti registration
      Integration gateways
      Pipeline placeholder
      Privacy posture
      Source authority
      Visible glyph artifacts
    Python Guard Tests
      Attribution guard
      Version guard
      Project guardrails
    GitHub Actions
      Attribution Guard
      Version Guard
      Sigil Project Guardrails
```

## Current Evidence

| Check | Current recorded result |
| --- | --- |
| Swift tests | 22 passed, 0 failed |
| Xcode simulator validation | 22 passed, 0 failed, 0 skipped |
| Attribution guard | Passed |
| Version guard | Passed |
| Project guardrails | Passed |
| Visible-glyph fixtures | Four golden profiles rendered and summarized |

## Merge Discipline

The repository expects:

- branch names free of attribution markers
- commit messages free of attribution markers
- PR titles and descriptions free of attribution markers
- changelog updates for material changes
- no unrelated refactors
- no dependency changes without explicit approval
- no version changes unless intentionally requested
