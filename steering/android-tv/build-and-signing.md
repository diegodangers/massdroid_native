# Android TV — Build, signing, and artifact verification

Read this document before building, downloading, or installing an APK.

## 1. Discover the TV build configuration

Before running any Gradle task, inspect the project and record:

| Field | Where to find it |
|---|---|
| TV module name | `settings.gradle` include list; look for a module with `leanback` in its name or dependencies |
| Product flavor | `build.gradle` `productFlavors` block; identify the flavor targeting TV |
| Build type | `debug`, `release`, or a custom type defined in `buildTypes` |
| Exact Gradle task | Combine: e.g. `assembleTvDebug`, `bundleTvRelease`; run `./gradlew tasks --group build` to list available tasks |
| Application ID | `applicationId` in the TV module's `build.gradle`, or its flavor override |
| Version code / name | `versionCode` and `versionName` in `defaultConfig` or the flavor block |
| Signing identity | The `signingConfig` block used by the target build type |
| JDK version | `compileOptions.sourceCompatibility` or project `java.toolchain` |
| SDK versions | `compileSdk`, `minSdk`, `targetSdk` in `defaultConfig` |
| Gradle wrapper | `gradle/wrapper/gradle-wrapper.properties` → `distributionUrl` |
| Output artifact | `build/outputs/apk/<flavor>/<type>/<module>-<flavor>-<type>.apk` or AAB equivalent |
| Architectures | `abiFilters` in `defaultConfig` or flavor; check native libraries in `jniLibs/` |
| Distribution channel | Is this a sideloaded test build or a Google Play release? |

Do not assume defaults. Record the actual values before building.

## 2. Build the TV variant

Use the project's configured Gradle wrapper. Do not upgrade it.

```sh
# Replace <task> with the discovered Gradle task (e.g. assembleTvDebug)
./gradlew --no-daemon <task>
```

After the build succeeds, record:
- The exact Gradle task used.
- The output artifact path, filename, and SHA-256:
  ```sh
  sha256sum <artifact-path>
  ```
- The workflow run URL and commit SHA (if built in CI).

## 3. Signing: trusted workflow boundary

**Test signing (sideload distribution):**
- Use a project-specific debug keystore already on record, not a freshly generated one.
- Keep the keystore in the CI secret store. Remove any temporary local copies after the build.
- Record the expected signer certificate SHA-256 from a verified build (see §4).
- For the first test distribution, follow the setup steps in the main `AGENTS.md` → "Set up persistent test signing."

**Release signing (Google Play):**
- Release signing secrets must only be available to approved production workflows.
- Never expose release signing material to pull-request or fork workflows.
- Keep test and release signing configurations separate (separate keystores, separate CI secrets, separate workflows or jobs).
- Least-privilege: the workflow job that signs should request only the permissions it needs.

**Signing verification after build:**
```sh
# Set ANDROID_BUILD_TOOLS to the installed SDK build-tools directory
"$ANDROID_BUILD_TOOLS/apksigner" verify --print-certs "$APK_PATH"
```
Compare the printed `Signer #1 certificate SHA-256 digest` against the expected fingerprint stored in the project's signing record. Stop if they do not match.

## 4. Record the expected signing fingerprint

Run this once against a known-good APK to establish the trusted fingerprint:

```sh
"$ANDROID_BUILD_TOOLS/apksigner" verify --print-certs "$TRUSTED_APK" \
  | grep "SHA-256"
```

Store the result (lowercase hex, no separators) in the app repository's `AGENTS.md` or build documentation as `ANDROID_DEBUG_SIGNER_SHA256`. Use this value in CI as described in the main `AGENTS.md`.

## 5. Verify a downloaded artifact before installing

After downloading a build artifact from CI and **before** running `adb install`:

```sh
# 1. Checksum — compare against the value recorded at build time
sha256sum ./downloaded.apk

# 2. Package identity and version
"$ANDROID_BUILD_TOOLS/aapt" dump badging ./downloaded.apk \
  | grep -E "^package:|^uses-sdk:"

# 3. Signer certificate
"$ANDROID_BUILD_TOOLS/apksigner" verify --print-certs ./downloaded.apk \
  | grep "SHA-256"

# 4. Architecture compatibility
"$ANDROID_BUILD_TOOLS/aapt" dump badging ./downloaded.apk \
  | grep "native-code"
```

Confirm all four before installing:
- SHA-256 matches the build's recorded checksum.
- Package name and version match the expected values.
- Signer SHA-256 matches the expected fingerprint.
- Architectures are compatible with the target TV device.

Stop and report any mismatch. Do not install an artifact that fails any check.

### Verification when deployment occurs on the TV

When SDK tools are unavailable on the installation host, verify package, version, architecture and signer in trusted CI or on a trusted SDK host. Record the verified APK SHA-256 alongside its immutable URL and compare the downloaded bytes against that checksum before installation. The APK checksum and signing certificate fingerprint are distinct. Stop if trusted verification evidence is missing. Never transfer signing keys or CI secrets to the TV or intermediary.

## 6. Upgrade test with existing data

After an authorized in-place update using any supported installation mechanism, verify:
- The app launches without a crash or forced setup flow.
- Sign-in state is preserved (the user is not logged out).
- Playback progress and position are preserved where the app supports them.
- User settings (audio track preference, subtitle language, etc.) are preserved.

A successful package replacement alone is not proof of data compatibility.
