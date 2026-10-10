# Verification And Release Governance

Sigil uses local verification and a pull-request Attribution Guard workflow to keep repository state auditable.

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
python3 -m unittest Tests/SigilGuardrailTests/test_sigil_guardrails.py
python3 -m unittest Tests/AttributionGuardTests/test_attribution_guard.py
python3 -m unittest Tests/VersionGuardTests/test_version_guard.py
```

The [wrapper](https://github.com/flynn33/Sigil/blob/main/scripts/verify-sigil-guardrails.sh) runs the strict project validator. When Swift is available it runs `swift package dump-package` and `swift test --parallel`; when Xcode is available it runs `xcodebuild -list`. That Xcode command checks project inventory, not compilation or simulator tests. Conditional skips and a successful wrapper exit must be distinguished from checks actually executed.

## GitHub Workflow Inventory

At the inspected source baseline `19a0e2b9e9ad6fbaec06b62d2e084f444e92e84b`, the only tracked workflow is [Attribution Guard](https://github.com/flynn33/Sigil/blob/main/.github/workflows/attribution-guard.yml), triggered by pull-request events. Version and strict project guardrails have local scripts; no active workflows for those checks were observed.

A direct push does not establish that pull-request-triggered checks ran. Report actual local command results and remote checks separately. Historical evidence does not establish a current pass.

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
    Local Guards
      Version Guard
      Sigil Project Guardrails
```

## Planning Synchronization And Remaining Verification

The [current planning update](https://github.com/flynn33/Sigil/blob/main/docs/roadmap.md) requires link, requirement-consistency, version/changelog, changed-path, and guard checks. A documentation-only synchronization preserves product/build/schema identities and native-project inputs. Proving those inputs unchanged does not establish fresh native build, simulator, device, or ASH conformance results.

Later ASH implementation requires source-backed conformance, deterministic-generation, geometry-quality, privacy, integrity, and safe-failure checks. The [removed personal-payload requirement](https://github.com/flynn33/Sigil/blob/main/docs/decisions/2026-10-10-no-personal-data-embedding.md) must not return as a payload round-trip acceptance gate. Existing mathematical/state serialization, artifact-integrity, collision, and Flare tests remain unless a separately scoped implementation proves a specific test encodes the superseded requirement.

## Inherited Phase 1 Evidence

The stored Phase 1 evidence reports the following results. These are historical evidence, not new runs for the October 10 planning revision.

| Check | Inherited recorded result |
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
