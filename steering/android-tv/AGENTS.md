# Android TV development and testing

## Non-negotiable safety rules

Read these rules before any build, install, or publish action. They override convenience in every case.

### Destructive operations require explicit approval
Never uninstall the installed app, clear its data, change its application ID, or generate a replacement signing key to work around an installation or update failure without explicit written approval. If an in-place installation fails using any deployment mechanism, stop and report:
- The installation error message.
- The installed version (package, version code, signer SHA-256).
- The build version (same fields).
- Whether signing certificates match.
Treat any destructive recovery as a separate, explicitly approved operation.

### Discover the actual TV build configuration before building
Inspect the existing project before choosing build commands. Identify and record:
- TV module name, product flavor, build type, and exact Gradle task.
- Resolved application ID, version code, version name, and signing identity.
- Project-required JDK, SDK version, and Gradle wrapper version.
- Expected output artifact path and supported device architectures.
- Distribution channel: sideloaded test APK or Google Play release.

Do not assume the TV module is named `app`, that `assembleDebug` builds the intended TV variant, or that the output filename matches any example in this file. Do not upgrade the toolchain or dependencies to produce a build unless explicitly requested.

> See [build-and-signing.md](build-and-signing.md) for the full discovery and signing workflow.

### Verify the downloaded APK before installing
After downloading a build artifact and before running `adb install`, verify:
- SHA-256 of the downloaded file matches the trusted build's recorded checksum.
- Package identity and version match the expected values.
- Signer certificate matches the expected fingerprint.
- The artifact came from the intended commit and workflow run.
- The APK is compatible with the target device (architecture, minSdk).

Stop on any mismatch. Do not install an unverified artifact.

> See [build-and-signing.md](build-and-signing.md) for the verification commands.

### Signing secrets must stay in trusted workflows
Signing material must only be available to approved workflows executing trusted source. Do not expose signing secrets to untrusted pull-request code. Separate unsigned validation from signed distribution. Use least-privilege workflow permissions. Keep test signing separate from production release signing.

### Report build, installation, and verification separately
Never infer a later stage from an earlier one:
- "The Gradle task passed" does not mean "the TV build works."
- "The APK was installed" does not mean "data was preserved."
- "The app launched" does not mean "navigation and playback were verified."

Report each stage explicitly. Mark any stage not performed. See [release-checklist.md](release-checklist.md) for the required handoff evidence.

## Build an Android TV app

- **Set up the TV entry point.** Declare the `android.software.leanback` feature and set its `required` value according to whether the app also supports phones and tablets. Declare `android.hardware.touchscreen` as optional. Give the TV activity a `MAIN` intent filter with `LEANBACK_LAUNCHER`, and supply the TV launcher icon and banner. Verify that the installed app appears in the launcher. [Create and run a TV app](https://developer.android.com/training/tv/get-started/create)
- **Design for viewing from the couch.** For a new UI, start with Compose for TV and use its TV-optimized components. Use readable text, sufficient contrast, and layouts that keep controls away from the screen edges. Make focus obvious on every interactive element and give icon-only controls accessible labels. [Compose for TV](https://developer.android.com/training/tv/playback/compose) · [TV focus system](https://developer.android.com/design/ui/tv/guides/styles/focus-system)
- **Make every core flow work with a remote.** Test launch, sign-in, browsing, search, dialogs, and playback with the five-way D-pad and Back. Give each screen a sensible initial focus, restore focus when returning from details or dismissing an overlay, and check for focus traps in scrolling lists. Back should dismiss the current overlay or return to the previous screen, eventually reaching the TV home screen. [Manage TV controllers](https://developer.android.com/training/tv/get-started/controllers) · [TV app quality](https://developer.android.com/develop/adaptive-apps/quality-guidelines/tv-app-quality)
- **Keep screen state and data access separate.** Use screen-level ViewModels to expose UI state and repositories to handle data access. Provide explicit loading, empty, error, and retry states. Persist user settings and playback progress as appropriate, and verify they survive process recreation. [Android architecture recommendations](https://developer.android.com/topic/architecture/recommendations)
- **Integrate playback with the platform.** For a new media app, evaluate Media3 ExoPlayer and a MediaSession for remote and system playback controls. Test play and pause, seeking where supported, audio and caption selection where available, and behavior when the user leaves or returns to the app. [Extend your media app to Android TV](https://developer.android.com/media/implement/surfaces/android-tv)
- **Test on a TV before release.** Use an Android TV emulator for quick checks and a physical TV or streaming device with its remote for the release smoke test. Cover fresh installs and in-place updates, readable focus and text at viewing distance, and recovery from network loss. For Google Play distribution, review the current TV quality criteria, required listing assets, and Android App Bundle requirements before submitting. [TV app quality](https://developer.android.com/develop/adaptive-apps/quality-guidelines/tv-app-quality)

## Preserve installed app data

- Check `git status --short --branch` before editing and preserve existing changes.
- For in-place updates, keep the installed app's application ID and signing identity. Check version compatibility before building. Use the project's configured Android SDK and Gradle wrapper.
- If the project uses a custom debug keystore, follow its signing configuration. When using Android's default debug keystore location, set `ANDROID_USER_HOME` to the directory containing the original `debug.keystore`. If the key is unavailable locally, use a CI environment configured with it or flag the blocker before building an update. Keep signing material in the CI secret store and remove temporary copies after the build.
- Run `apksigner verify --print-certs "$APK_PATH"` and compare the signer certificate SHA-256 against the expected fingerprint from a trusted build or the project's signing records. Verify the application ID with `aapt dump badging "$APK_PATH"`. Resolve any mismatch before publishing or installing. [apksigner](https://developer.android.com/tools/apksigner)

## Set up persistent test signing

1. Before distributing the first test APK, create a project-specific debug keystore or retain the one already used by installed test builds. Keep an encrypted backup in the team's credential vault so a maintainer can recover it independently of CI. Record the expected application ID and signer certificate SHA-256 from a verified build in the app repository. For an existing installed app, recover the original key before publishing updates.
2. From a trusted machine with the original keystore and write access to the app repository's Actions secrets, set the repository secret once. Replace `OWNER/REPO` and `/secure/path/debug.keystore` with the app repository and the backup or local keystore path. Base64 encodes the bytes for transport. GitHub Actions stores the value as a secret.

   ```bash
   set -o pipefail
   base64 < /secure/path/debug.keystore | tr -d '\n' |
     gh secret set ANDROID_DEBUG_KEYSTORE_BASE64 --repo OWNER/REPO
   ```

3. Commit the signing and verification steps to a workflow under `.github/workflows/` in the app repository. Keep the workflow path, secret name, expected application ID, and certificate fingerprint in that repository's `AGENTS.md` or build documentation. Future agent sessions can discover and run the workflow from a fresh checkout. The runner receives the secret at build time, and the local agent only needs permission to dispatch the workflow and inspect its run. Keep keystores, passwords, and encoded secret values out of source control and chat.

### GitHub Actions example

Add these steps after checkout and toolchain setup in the app's trusted test-build job. This example uses Android's default debug signing configuration. If the app overrides signing, point its Gradle configuration at the restored keystore and provide any required passwords through CI secrets. Adjust the Gradle task and APK path for the project. Configure the public `ANDROID_DEBUG_SIGNER_SHA256` and `ANDROID_DEBUG_APPLICATION_ID` repository variables from the trusted signing record.

```yaml
- name: Build and verify APK
  shell: bash
  env:
    KEYSTORE_BASE64: ${{ secrets.ANDROID_DEBUG_KEYSTORE_BASE64 }}
    EXPECTED_SIGNER: ${{ vars.ANDROID_DEBUG_SIGNER_SHA256 }}
    EXPECTED_APP_ID: ${{ vars.ANDROID_DEBUG_APPLICATION_ID }}
  run: |
    set -euo pipefail
    : "${KEYSTORE_BASE64:?Configure the original debug keystore as an Actions secret}"
    : "${EXPECTED_SIGNER:?Configure the expected certificate SHA-256}"
    : "${EXPECTED_APP_ID:?Configure the expected debug application ID}"
    umask 077
    ANDROID_USER_HOME=$(mktemp -d "$RUNNER_TEMP/android-user.XXXXXX")
    export ANDROID_USER_HOME
    trap 'rm -rf -- "$ANDROID_USER_HOME"' EXIT
    printf '%s' "$KEYSTORE_BASE64" | base64 --decode > "$ANDROID_USER_HOME/debug.keystore"
    test -s "$ANDROID_USER_HOME/debug.keystore"
    unset KEYSTORE_BASE64
    ./gradlew --no-daemon assembleDebug
    apk=app/build/outputs/apk/debug/app-debug.apk
    # Set ANDROID_BUILD_TOOLS to the installed SDK build-tools directory in CI.
    certs=$("${ANDROID_BUILD_TOOLS:?Set the SDK build-tools directory}/apksigner" verify --print-certs "$apk")
    grep -Fxq "Signer #1 certificate SHA-256 digest: $EXPECTED_SIGNER" <<< "$certs"
    badging=$("$ANDROID_BUILD_TOOLS/aapt" dump badging "$apk")
    grep -Fq "package: name='$EXPECTED_APP_ID'" <<< "$badging"
```

Set `ANDROID_BUILD_TOOLS` in the job environment before running the example. Store the expected fingerprint as lowercase hexadecimal without separators. Put the publishing or artifact upload step after verification so a failed signing check stops distribution. [GitHub Actions secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)

## Track work on the GitHub roadmap

- Use the app repository's designated GitHub roadmap (project or milestone). Search for an existing issue before creating one. When a feature or app change is agreed, create or update its issue, add it to the roadmap, and record the intended outcome and how to verify it.
- Link the implementation PR or commit and any relevant validation or build evidence to the issue. Close the issue as completed once the change has landed and its acceptance criteria are met. Keep blocked work or work awaiting required validation open and record what remains.

## Publish a TV test build

Start the project's configured debug APK build immediately after implementing an app change. Use the trusted workflow as soon as the intended source commit reaches its configured publishing ref. Use the project's usual merge process to reach that ref. For feature branches, run the available debug build or unsigned validation while waiting to merge. Documentation-only and roadmap-only edits do not need an APK. For a manually dispatched workflow, start it explicitly and verify that the run built the intended source commit. Wait for the build, APK verification, and publishing steps to pass. Use an immutable download URL when the publisher provides one, and share it with the build or workflow link.

## Deploy a test APK to Android TV

An install-only request ends after verifying the installed package and version. Leave the app unopened unless the user also asks to launch it or run an on-device test.

Prefer direct TV SSH (Termux or another approved environment) with authorized local ADB; use an interactive Android package installer only with user confirmation, and retain Home Assistant/external ADB as fallback. SSH access alone does not grant package installation privileges. Confirm authorization, SSH host identity, device identity, Android version, architecture, storage, tools, and actual debugging endpoint before installation. Keep hosts, credentials and pairing codes outside source control.

Verify the intended workflow, source commit, immutable APK publication URL, file SHA-256, package ID, version and signer before installation. Trusted CI or a trusted SDK host may verify package and signer; the deployment host must match the trusted file checksum. Preserve the installed package ID and original signing key; use in-place replacement only. Stop on checksum, signature, package or version incompatibility; never uninstall, clear data, force downgrade or weaken security as a workaround. Fall back only for connectivity, tool or permission limitations. Report installation, launch and data retention separately.

See [device-testing.md](device-testing.md) for deployment procedures.

## Cross-model delegation in T3 Code

When running in T3 Code with `delegate_task` available, call `orchestrator_capabilities` once per thread and delegate specialized TV subtasks (always using `isolation: "shared"` and self-contained prompts, with no nested delegation):

- **TV screenshot capture + visual/focus inspection:** `codex` / `gpt-6.1-terra` (`{"reasoningEffort":"medium"}`) — save captures to a gitignored path (e.g. `.artifacts/`) and return both the file path and visual findings.
- **Large `adb logcat` triage:** `antigravity` / `gemini-3.8-flash` (`{"thought_level":"low"}`) — extract stack traces and key errors without polluting parent context.
- **Stubborn native, playback, visualizer, or lifecycle bugs:** `codex` / `gpt-6.2-astra` (`{"reasoningEffort":"high"}`).
- **Pre-publish cross-lab PR review:** `antigravity` / `claude-opus-5-5` (`{"thought_level":"high"}`) for GPT/Gemini diffs; `codex` / `gpt-6.2-astra` (`{"reasoningEffort":"high"}`) for Claude diffs.
- **Signing, keystore, or security audits:** `antigravity` / `gemini-4-carbon` (`{"thought_level":"high"}`).

If `delegate_task` or the target provider is unavailable, complete the step directly. For full routing rules across all project types, use the `t3-code/` steering set in `diegodangers/steering-files`.

## Supporting documents

Before building, testing, or publishing, read the applicable document:

- [build-and-signing.md](build-and-signing.md) — Build variant discovery, trusted signing boundary, downloaded-artifact verification, and upgrade testing.
- [device-testing.md](device-testing.md) — Remote-navigation checklist, lifecycle and playback acceptance criteria, device matrix, and Play submission checks.
- [release-checklist.md](release-checklist.md) — Pre-build through validation checklist and the required handoff report.
