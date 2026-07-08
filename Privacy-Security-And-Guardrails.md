# Privacy Security And Guardrails

Sigil Phase 1 is local-first. Privacy, diagnostics, source boundaries, version control, and attribution policy are enforced by code, tests, scripts, and GitHub Actions.

## Privacy Posture

| Control | Current state |
| --- | --- |
| Analytics SDK | Absent |
| Backend endpoint | Absent |
| Personal-data network client | Absent |
| Diagnostics | Local only |
| Sensitive-data logging | Disabled |
| Secure storage | Modeled readiness; no sensitive persistence in current phase |

## Local-Only Flow

```mermaid
flowchart LR
    Services["Service status"]
    Evidence["Evidence records"]
    Diagnostics["LocalDiagnosticReport"]
    Dashboard["Dashboard"]

    Services --> Evidence
    Evidence --> Diagnostics
    Diagnostics --> Dashboard
    Diagnostics -. "remoteTransmissionEnabled = false" .-> Dashboard
```

## Guardrail Stack

```mermaid
flowchart TB
    Worktree["Repository changes"]
    Attribution["Attribution guard"]
    Version["Version guard"]
    Policy["Project guardrails"]
    Tests["Swift and Python tests"]
    Actions["GitHub Actions"]
    Merge["Merge eligibility"]

    Worktree --> Attribution
    Worktree --> Version
    Worktree --> Policy
    Worktree --> Tests
    Attribution --> Actions
    Version --> Actions
    Policy --> Actions
    Tests --> Actions
    Actions --> Merge
```

## Enforced Areas

- Attribution markers are rejected in content, branch names, commit messages, and PR text.
- `VERSION` must follow the configured stage/version scheme.
- `CHANGELOG.md` must include the current version entry.
- Material repository changes must update `CHANGELOG.md`.
- Required project evidence files must exist.
- JSON files must parse.
- Forsetti internals must not be copied.
- Superseded ASH implementation markers must remain absent.
- Aeostara boundaries must remain separated and baseline-pinned.

## Operational Rule

When a safety check fails, the failure is addressed directly. Tests and guards are not weakened to make a change pass.
