# Android TV development and testing

## Non-negotiable safety rules

Read these rules before any build, install, or publish action. They override convenience in every case.

### Destructive operations require explicit approval
Without explicit written approval, never use the following actions to resolve an installation or update failure.

- Removal of the installed app
- Deletion of app data
- Change of application ID
- Generation of a replacement signing key

If an in-place installation fails by any deployment method, stop. Report the following information.

- The installation error message.
- The installed version (package, version code, signer SHA-256).
- The build version (same fields).
- Whether signing certificates match.

Treat any destructive recovery as a separate operation that requires explicit approval.

### Discover the actual TV build configuration before building
Before you select build commands, inspect the existing project. Record the following details.

- TV module name, product flavor, build type, and exact Gradle task.
- Resolved application ID, version code, version name, and signing identity.
- Project-required JDK, SDK version, and Gradle wrapper version.
- Expected output artifact path and supported device architectures.
- Distribution channel: sideloaded test APK or Google Play release.

Do not assume the TV module name is `app`. Do not assume `assembleDebug` builds the intended TV variant. Do not assume the output filename matches any example in this file. Do not upgrade the toolchain or dependencies to produce a build unless explicitly requested.

> See [build-and-signing.md](build-and-signing.md) for the full discovery and signing workflow.

### Verify the test APK before installing
Before you run `adb install`, complete the following checks.

- Record the APK SHA-256. For a downloaded artifact, compare it with the trusted build's recorded checksum.
- Check the package identity and version against the expected values.
- Compare the signer certificate with the expected fingerprint.
- Confirm that the intended local build or CI commit and workflow run produced the APK.
- Check that the target device supports the APK (architecture, minSdk).

Stop on any mismatch. Do not install an unverified artifact.

> See [build-and-signing.md](build-and-signing.md) for the verification commands.

### Signing secrets must stay in trusted workflows
Make signing material available only to approved workflows that run trusted source. Do not expose signing secrets to untrusted pull-request code. Separate unsigned validation from signed distribution. Use least-privilege workflow permissions. Keep test signing separate from production release signing.

### Report build, installation, and verification separately
Never infer a later stage from an earlier one.

- "The Gradle task passed" does not mean "the TV build works."
- "The APK was installed" does not mean "data was preserved."
- "The app launched" does not mean "navigation and playback were verified."

Report each stage explicitly. Mark any stage not performed. See [release-checklist.md](release-checklist.md) for the required handoff evidence.

## Build an Android TV app

- **Set up the TV entry point.** Declare the `android.software.leanback` feature. Set `required` according to whether the app also supports phones and tablets. Declare `android.hardware.touchscreen` as optional. Give the TV activity a `MAIN` intent filter with `LEANBACK_LAUNCHER`. Supply the TV launcher icon and banner. Verify that the installed app appears in the launcher. [Create and run a TV app](https://developer.android.com/training/tv/get-started/create)
- **Design for viewing from the couch.** For a new UI, use Compose for TV with its TV-optimized components. Use readable text, sufficient contrast, and layouts that keep controls away from the screen edges. Make focus obvious on every interactive element. Give icon-only controls accessible labels. [Compose for TV](https://developer.android.com/training/tv/playback/compose) · [TV focus system](https://developer.android.com/design/ui/tv/guides/styles/focus-system)
- **Make every core flow work with a remote.** Test launch, sign-in, browsing, search, dialogs, and playback with the five-way D-pad and Back. Give each screen a sensible initial focus. When the user returns from details or dismisses an overlay, restore focus. Check for focus traps in scrolling lists. Back should dismiss the current overlay or return to the previous screen, eventually reaching the TV home screen. [Manage TV controllers](https://developer.android.com/training/tv/get-started/controllers) · [TV app quality](https://developer.android.com/develop/adaptive-apps/quality-guidelines/tv-app-quality)
- **Keep screen state and data access separate.** Use screen-level ViewModels to expose UI state. Use repositories for data access. Provide explicit loading, empty, error, and retry states. Where applicable, save user settings and playback progress. Verify that the app retains these values after process recreation. [Android architecture recommendations](https://developer.android.com/topic/architecture/recommendations)
- **Integrate playback with the platform.** For a new media app, evaluate Media3 ExoPlayer and a MediaSession for remote and system playback controls. Test play and pause, seeking where supported, and audio and caption selection where available. Test behavior when the user leaves or returns to the app. [Extend your media app to Android TV](https://developer.android.com/media/implement/surfaces/android-tv)
- **Test on a TV before release.** Use an Android TV emulator for quick checks. Use a physical TV or streaming device with its remote for the release smoke test. Cover fresh installs and in-place updates, readable focus and text at viewing distance, and recovery from network loss. For Google Play distribution, review the current TV quality criteria, required listing assets, and Android App Bundle requirements before submitting. [TV app quality](https://developer.android.com/develop/adaptive-apps/quality-guidelines/tv-app-quality)

## Preserve installed app data

- Before you edit files, check `git status --short --branch`. Preserve existing changes.
- For in-place updates, keep the installed app's application ID and signing identity. Check version compatibility before building. Use the project's configured Android SDK and Gradle wrapper.
- Before the first test distribution, follow [Set up persistent test signing](build-and-signing.md#set-up-persistent-test-signing). For the signing configuration, follow [section 3 of build-and-signing.md](build-and-signing.md#3-signing-trusted-workflow-boundary).
- Build test APKs locally. CI builds require a push. Before you use CI, follow the [push rules](https://github.com/diegodangers/steering-files/blob/e91c7451b7d272e1dcf7199ac7f63ea7c16b69fd/git-workflow/AGENTS.md#push-only-release-candidates).
- If the key is unavailable locally, report the blocker before the update build. Do not uninstall the app to change the signing key. Keep signing material in the CI secret store. After the build, remove temporary copies.
- Run `apksigner verify --print-certs "$APK_PATH"`. Compare the signer certificate SHA-256 with the expected fingerprint from a trusted build or the project's signing records. Verify the application ID with `aapt dump badging "$APK_PATH"`. Resolve any mismatch before publishing or installing. [apksigner](https://developer.android.com/tools/apksigner)

## Authorize and sequence app changes

- For app-affecting changes, run the applicable local validation and TV build when available. Documentation-only and roadmap-only changes do not need an APK.
- If the user requests installation, install a verified build on the physical TV. A project can also authorize installation by explicitly naming a dedicated test TV and defining the installation trigger. A device name alone identifies the target. When the project trigger applies, install the verified build on that TV. For an existing package, use an in-place installation.
- If installation is authorized but the target is unclear, list devices with `adb devices -l`. Ask which TV to use. Continue local work. Use the selected serial for every device command.
- If compatible local signing is unavailable, report the blocker. If the user designates a release candidate or explicitly requests a push, you can use a verified artifact from trusted CI built from the same changes. If direct ADB is unavailable, use a configured fallback for the same TV. Report any remaining blocker. Follow [device-testing.md](device-testing.md#6-local-adb-installation-and-deployment-fallbacks) for deployment and verification.
- Test publication requires a user request or an explicit project workflow, publishing ref, test audience and trigger. A publication trigger does not authorize a push. Follow existing validation and merge gates. If a physical-TV test gates publication, use a local APK or a build-only CI artifact for that test. CI can publish without a connected TV when the project gates allow it.
- On request or at the specified trigger, publish the verified test APK. Verify that the workflow built the intended commit. Wait for the requested build and publishing steps. Share the artifact and workflow links.
- Public distribution and Google Play publication require a user request that covers the intended audience or track. This includes uploads to a Play test track. Release preparation can proceed through artifact verification while publication and dependent device checks remain pending.
- For roadmap issues, follow the [backlog tracking rules](https://github.com/diegodangers/steering-files/blob/e91c7451b7d272e1dcf7199ac7f63ea7c16b69fd/backlog/AGENTS.md).

Destructive recovery still requires explicit written approval. Follow [release-checklist.md](release-checklist.md) for sideload and Google Play gates.

## Cross-model delegation in T3 Code

When running in T3 Code, follow the [T3 model selection and delegation guidance](../t3-code/AGENTS.md) in `diegodangers/steering-files`. It covers whole-task routing as well as TV screenshots, log triage, debugging, PR review, and signing audits. If the link fails, read the upstream entry point with the authenticated GitHub CLI.

```sh
gh api -H "Accept: application/vnd.github.raw" repos/diegodangers/steering-files/contents/t3-code/AGENTS.md
```

Resolve its supporting links in the same upstream directory.

## Supporting documents

For technical documentation, use the [technical writing policy](../technical-writing/AGENTS.md).

Before you build, test or publish, read the applicable documents below.

- [build-and-signing.md](build-and-signing.md) — Build variant discovery, trusted signing boundary, persistent test signing setup with a CI example, APK verification, and upgrade testing.
- [device-testing.md](device-testing.md) — Remote-navigation checklist, lifecycle and playback acceptance criteria, device matrix, and Play submission checks.
- [release-checklist.md](release-checklist.md) — Pre-build through validation checklist and the required handoff report.
