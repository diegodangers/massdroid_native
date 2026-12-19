# Android TV — Release checklist and handoff report

Use this checklist for build handoffs, device tests, and releases. Apply the gates for the requested stage and distribution path. See [authorization and sequencing](AGENTS.md#authorize-and-sequence-app-changes) before installing or publishing.

## Build and artifact evidence

- [ ] Record the exact variant and Gradle task, effective Gradle runtime JDK, compiler toolchain, and signing configuration. See [build discovery](build-and-signing.md#1-discover-the-tv-build-configuration).
- [ ] Record the source commit and worktree state for local builds, or the commit and workflow run for CI builds.
- [ ] Record the exact artifact path, SHA-256, package, version code and name, and applicable certificate SHA-256. For CI, tie the trusted build summary to the published artifact.

## Sideloaded test APK

- [ ] Verify APK identity, version, signer, and provenance. Record minimum SDK and any native ABIs. CI can complete artifact verification without a device. See [APK verification](build-and-signing.md#5-verify-the-apk-before-installing).
- [ ] Before installation, confirm authorization and the selected TV's identity, SDK, ABI compatibility, available space, and supported deployment mechanism. Verify transferred or downloaded bytes against the trusted checksum.
- [ ] Before an update, confirm the installed package, version compatibility, and signer. Install in place. If installation fails, stop before recovery. Report the failure.
- [ ] Verify the installed package and version, launcher entry, launch, and affected flows. Use a physical remote for focus, navigation, and Back checks. Verify retained sign-in, settings, and playback progress on upgrades where applicable.
- [ ] Remove temporary deployment copies after verification. Follow [the device procedures](device-testing.md#6-local-adb-installation-and-deployment-fallbacks).
- [ ] Before test distribution, check the authorized audience/ref and any project-specific validation gates. If the project requires device testing before publishing, use a local APK or build-only CI artifact for that test.

## Google Play gates

- [ ] Verify the AAB and its upload certificate before uploading. Record the intended track. Confirm that the user requested publication to that track. See [AAB verification](build-and-signing.md#6-google-play-artifact-verification).
- [ ] Recheck the official [Google Play TV submission criteria](device-testing.md#5-google-play-submission-checks). Record the review date.
- [ ] Before production rollout, install the release candidate through a Play test track on a physical TV. Verify the installed package, version, and app signing certificate against Play Console.
- [ ] For a first release, verify a fresh install. Run a smoke test on that installation. For an update, test an in-place upgrade from a build that Google Play installed. Verify that the upgrade retains data. Record the starting and resulting versions.
- [ ] Complete the applicable project release checks. Confirm that the user requested the production rollout. If a required check remains outstanding, mark production readiness pending.

## Device and release validation

For routine TV tests, cover the affected flows. For release candidates, run the physical-TV smoke test and applicable project checks. Use the [remote navigation](device-testing.md#2-remote-navigation-regression-checklist) and [lifecycle and playback](device-testing.md#3-lifecycle-and-playback-acceptance-criteria) checklists. If the change affects performance or a project gate requires measurement, measure [performance](device-testing.md#4-performance-gate).

## Handoff report

Use **passed**, **failed**, **blocked**, **not run**, or **not applicable** for each stage. For any status other than **passed**, include the reason. If a required check remains outstanding, mark the stage pending. If the distribution gates permit it, you can hand off a verified APK with device checks pending.

| Stage | Evidence to record | Status |
|---|---|---|
| Built | Source commit, ref, worktree state, module, variant, exact task, and workflow run if applicable | |
| Artifact obtained | Path, file name, SHA-256, and immutable download URL where available | |
| Artifact verified | Package, versions, certificate SHA-256 and role, minimum SDK and native ABIs for an APK | |
| Installed | TV model, Android version, ABI, route or Play track and installation type (fresh install or upgrade). Previous and current versions, package manager result and installed signer where required. | |
| Launched | Launcher entry, launch result, and relevant startup errors | |
| Device checks | Tests run, remote navigation where applicable, playback/lifecycle results, and retained data for upgrades | |
| Performance | Device, build, metric, measurement method, and result when required | |
| Play readiness | Policy check date, test-track evidence, and outstanding production gates | |
| Published | Authorized audience or track and publication evidence, if applicable | |

Record any gaps and who can resolve them. Report each stage using its own evidence.
