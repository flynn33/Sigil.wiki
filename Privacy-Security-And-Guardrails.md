# Privacy Security And Guardrails

Sigil Phase 1 is local-first. Privacy, diagnostics, source boundaries, version control, and attribution policy are enforced by code, tests, local scripts, and the pull-request Attribution Guard workflow.

## Privacy Posture

| Control | Current state |
| --- | --- |
| Analytics SDK | Absent |
| Backend endpoint | Absent |
| Personal-data network client | Absent |
| Diagnostics | Local only |
| Sensitive-data logging | Disabled |
| Secure storage | Modeled readiness; no sensitive persistence in current phase |

## Retained Product Privacy Requirements

The [current plan](https://github.com/flynn33/Sigil/blob/main/docs/project-plan.md) retains on-device personal input and a separate local PersonalCodex. Apple-native secure storage and encryption at rest are required before persistent sensitive records are introduced; the current readiness status does not establish that implementation. The no-analytics, no-app-backend, and no-personal-data-upload boundary has no optional network phase. Specified Apple Maps/geocoding and Apple system-service behavior must be disclosed separately from application data collection.

The [October 10 decision](https://github.com/flynn33/Sigil/blob/main/docs/decisions/2026-10-10-no-personal-data-embedding.md) removes extra personal-payload embedding, decoding, and recovery from the glyph. It preserves mathematical state, canonical source data, digest integrity, valid local-artifact recovery, containment, editing undo, and canonical/Flare separation. A separately selected PersonalCodex/report export remains user-initiated product work. Removing embedding does not guarantee that an input-derived Sigil reveals no information about its inputs.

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
    Local["Local verification"]
    Actions["Pull-request Attribution Guard"]
    Merge["Merge eligibility"]

    Worktree --> Attribution
    Worktree --> Version
    Worktree --> Policy
    Worktree --> Tests
    Attribution --> Local
    Version --> Local
    Policy --> Local
    Tests --> Local
    Attribution --> Actions
    Local --> Merge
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

The observed repository workflow inventory contains only `.github/workflows/attribution-guard.yml`, triggered by pull-request events. Version and strict project guardrails have local scripts. A direct push does not establish that the pull-request workflow ran; see [[Verification And Release Governance]] for evidence distinctions.
