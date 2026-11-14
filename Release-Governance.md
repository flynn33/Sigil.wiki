# Release Governance

## Versioning

Sigil versions use `STAGE.major.feature.patch` with stages `PA` (pre-alpha), `A` (alpha), and `R` (release). Current stage: `PA`.

- The repository `VERSION` file is the source of truth (currently `PA.0.7.0`, build 10).
- The SigilApp marketing version (`MARKETING_VERSION`) and `CFBundleShortVersionString` track the repository `VERSION`; `CFBundleVersion`/`CURRENT_PROJECT_VERSION` remain the platform build number.
- `CHANGELOG.md` must contain a heading matching the current `VERSION`; material repository changes include a changelog entry.

Policy detail: [`docs/release/version-policy.md`](https://github.com/flynn33/Sigil/blob/main/docs/release/version-policy.md).

## Verification route

Hosted CI workflows are not tracked (removed 2026-10-24 to stop runner spend). The local verification wrapper is the route:

```bash
bash scripts/verify-sigil-guardrails.sh
```

Focused guards: strict project guardrail validator, attribution guard, version/changelog guard, and the guard unit-test suites. Run local checks and report actual results; do not infer a pass from historical evidence.

## Guardrails

- **Attribution:** no development-tool or generated-authorship markers in content, paths, branch names, or commit messages.
- **Version:** `STAGE.major.feature.patch` format, changelog coverage, allowed progression sequence.
- **Project guardrails (strict):** required evidence files present, all JSON parses, source-authority boundaries intact, no Forsetti internals copied, no superseded ASH behavior as canonical, Aeostara platform boundaries separated and baseline-pinned.

Detail: [`docs/verification.md`](https://github.com/flynn33/Sigil/blob/main/docs/verification.md).

## Boundaries

Development compilation and testing are the agent route. Candidate/distribution builds, signing for distribution, notarization, releases, deployment, and shipping are operator-only. Source publication is not a release grant.
