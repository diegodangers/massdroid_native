# Android TV — Release checklist and handoff report

Complete this checklist and attach the handoff report to every build handoff, test request, or release. Mark items not applicable with `n/a` and explain why.

## Pre-build

- [ ] `git status --short --branch` shows no unintended dirty changes.
- [ ] TV build configuration discovered and recorded (see [build-and-signing.md §1](build-and-signing.md#1-discover-the-tv-build-configuration)).
- [ ] Application ID and signer fingerprint confirmed against the project's signing record.
- [ ] Signing material available to the trusted CI workflow (not to PR/fork runs).
- [ ] Distribution channel confirmed: sideloaded test APK or Google Play release.

## Build

- [ ] Exact Gradle task run (not assumed): recorded below.
- [ ] Build succeeded with no suppressed errors.
- [ ] Output artifact path, filename, and SHA-256 recorded.
- [ ] Workflow run URL and source commit SHA recorded.

## Artifact verification (before install)

- [ ] SHA-256 of the downloaded file matches the build's recorded checksum.
- [ ] Package name and version match expected values (`aapt dump badging`).
- [ ] Signer certificate SHA-256 matches the expected fingerprint (`apksigner verify --print-certs`).
- [ ] Architectures compatible with the target TV device.
- [ ] Artifact came from the intended commit and workflow run.

## Device installation

- [ ] Installation authorized; target identity, storage and Android installation capability confirmed.
- [ ] Deployment route recorded and downloaded checksum verified.
- [ ] Authorized in-place installation succeeded and installed package/version verified (or failure reported; no destructive workaround).
- [ ] Temporary deployment files removed after verification.
- [ ] Fresh install tested: app appears in launcher, launches without crash.
- [ ] Upgrade install tested: sign-in, settings, and playback progress preserved.

## TV validation

- [ ] Remote-navigation checklist completed on a physical TV with a physical remote (see [device-testing.md §2](device-testing.md#2-remote-navigation-regression-checklist)).
- [ ] Lifecycle and playback scenarios tested (see [device-testing.md §3](device-testing.md#3-lifecycle-and-playback-acceptance-criteria)).
- [ ] Performance measured on release/optimized build (see [device-testing.md §4](device-testing.md#4-performance-gate)).
- [ ] Google Play submission checks completed (Play releases only; see [device-testing.md §5](device-testing.md#5-google-play-submission-checks)).

## Gaps and blockers

List anything not performed, blocked, emulator-only, or unverified:

| Item | Reason not completed | Owner |
|---|---|---|
| | | |

---

## Handoff report

Fill in every field. Do not leave a field blank; write "not performed" or "n/a — [reason]" if applicable.

| Area | Field | Value |
|---|---|---|
| **Source** | Commit SHA | |
| | Branch / ref | |
| | Worktree dirty? | |
| **Build** | TV module | |
| | Product flavor | |
| | Build type | |
| | Exact Gradle task | |
| | Workflow run URL | |
| **Artifact** | Filename | |
| | Immutable download URL / publication commit | |
| | SHA-256 | |
| | Package name | |
| | Version code | |
| | Version name | |
| | Signer SHA-256 | |
| **Device** | Model | |
| | Android version | |
| | Architecture | |
| **Installation** | Type | Fresh install / Upgrade |
| | Deployment route / SSH result | |
| | Android installation mechanism | |
| | Previous / installed version | |
| | Package manager result / fallback reason | |
| | Result | |
| **Validation** | Tests run | |
| | Test results | |
| | Data preserved? | |
| **Gaps** | Not run / blocked / emulator-only | |

**Stages completed (check each that is confirmed with evidence):**
- [ ] Built — Gradle task passed and artifact recorded
- [ ] Downloaded — artifact fetched from CI
- [ ] Verified — checksum, package, and signer confirmed
- [ ] Installed — authorized installation succeeded and resulting package verified on the target TV
- [ ] Launched — app appears in launcher and opens without crash
- [ ] Navigation verified — remote-navigation checklist passed on a physical TV with a physical remote
- [ ] Data verified — sign-in, settings, and playback progress preserved (upgrade only)

Never infer a later stage from an earlier one. If a stage was not performed, leave its checkbox unchecked and note it in Gaps.
