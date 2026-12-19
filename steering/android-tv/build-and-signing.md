# Android TV — Build, signing, and artifact verification

Read this document before building, downloading, or installing an APK.

## 1. Discover the TV build configuration

Before the build, inspect the project. Record the values in the table.

| Field | Where to find it |
|---|---|
| TV module name | Check the `settings.gradle` include list. Look for a module with `leanback` in its name or dependencies. |
| Product flavor | In the `productFlavors` block of `build.gradle`, identify the TV flavor. |
| Build type | `debug`, `release`, or a custom type defined in `buildTypes` |
| Exact Gradle task | Run `./gradlew tasks --group build` to list available tasks. Examples include `assembleTvDebug` and `bundleTvRelease`. |
| Application ID | `applicationId` in the TV module's `build.gradle`, or its flavor override |
| Version code / name | `versionCode` and `versionName` in `defaultConfig` or the flavor block |
| Signing identity | The `signingConfig` block used by the target build type |
| Gradle runtime JDK | Project and CI Gradle configuration, including daemon JVM criteria or `JAVA_HOME`. Check the effective JVM with the wrapper's `--version` output. Compare it with the AGP and Gradle compatibility requirements. |
| Compiler JDK and language level | Java or Kotlin toolchain configuration and `compileOptions.sourceCompatibility`. |
| SDK versions | `compileSdk`, `minSdk`, `targetSdk` in `defaultConfig` |
| Gradle wrapper | `gradle/wrapper/gradle-wrapper.properties` → `distributionUrl` |
| Output artifact | `build/outputs/apk/<flavor>/<type>/<module>-<flavor>-<type>.apk` or AAB equivalent |
| Architectures | Check `abiFilters` in `defaultConfig` or the flavor. Check native libraries in `jniLibs/`. |
| Distribution channel | Is this a sideloaded test build or a Google Play release? |

Do not assume defaults. Record the actual values before building.

## 2. Build the TV variant

Build the TV test APK locally from the working checkout with the project's configured Gradle wrapper. Use `gradlew.bat` on Windows. Do not upgrade the wrapper.

```sh
# Replace <task> with the discovered Gradle task (e.g. assembleTvDebug)
./gradlew --no-daemon <task>
```

After a successful build, record these details.

- The exact Gradle task used.
- The output artifact path, filename, and SHA-256.
  ```sh
  sha256sum "$APK_PATH"
  ```
- The workflow run URL and commit SHA (if built in CI).

## 3. Signing: trusted workflow boundary

**Test signing (sideload distribution):**
- Use the project-specific debug keystore on record. Do not generate a new key for updates.
- If the project supports an explicit keystore path in CI, prefer that path in the variant's signing configuration. If the file is missing, fail the build. For default debug signing with compatible tools, set `ANDROID_USER_HOME` to the directory that contains the original `debug.keystore`. Older tools can use `ANDROID_SDK_HOME` as the parent of `.android`. Confirm the variant's resolved store and certificate with Gradle's `signingReport` or the explicit signing configuration. Verify the final APK signer in either case before upload.
- Use the project's trusted local test keystore for local builds. Keep CI copies in the CI secret store. After the build, remove temporary local copies.
- Record the expected signer certificate SHA-256 from a verified build (see §4).
- For the first test distribution, follow [Set up persistent test signing](#set-up-persistent-test-signing).

**Release signing (Google Play):**
- Restrict release signing secrets to approved production workflows.
- Never expose release signing material to pull-request or fork workflows.
- Keep test and release signing configurations separate (separate keystores, separate CI secrets, separate workflows or jobs).
- The signing job should request only the permissions it needs.

**Signing verification after build:**
```sh
# Set ANDROID_BUILD_TOOLS to the installed SDK build-tools directory
"$ANDROID_BUILD_TOOLS/apksigner" verify --print-certs "$APK_PATH"
```
Compare the printed `Signer #1 certificate SHA-256 digest` against the expected fingerprint stored in the project's signing record. Stop if they do not match.

### Set up persistent test signing

1. Before the first test distribution, retain the existing project debug keystore or create one for a new installation. Keep an encrypted backup in the team's credential vault so a maintainer can recover it independently of CI. Record the expected application ID and signer certificate SHA-256 from a verified build in the app repository. For an existing installed app, recover the original key before publishing updates.
2. Use a trusted machine with the original keystore and write access to the app repository's Actions secrets. Set the repository secret once. Replace `OWNER/REPO` and `/secure/path/debug.keystore` with the app repository and the backup or local keystore path. Base64 encodes the bytes for transport. GitHub Actions stores the value as a secret.

   ```bash
   set -o pipefail
   base64 < /secure/path/debug.keystore | tr -d '\n' |
     gh secret set ANDROID_DEBUG_KEYSTORE_BASE64 --repo OWNER/REPO
   ```

3. Commit the signing and verification steps to a workflow under `.github/workflows/` in the app repository. Keep the workflow path, secret name, expected application ID, and certificate fingerprint in that repository's `AGENTS.md` or build documentation.

   From a fresh checkout, an agent can find and run the workflow. The runner receives the secret at build time. The local agent only needs permission to dispatch the workflow and inspect the run. Keep keystores, passwords, and encoded secret values out of source control and chat.

#### GitHub Actions example

This example uses a Linux runner with Bash and unzip. After checkout and toolchain setup, add this step to the app's trusted test-build job. The example shows the default debug signing fallback for projects that support `ANDROID_USER_HOME`. If the app overrides signing, point its Gradle configuration at the restored keystore. Provide any required passwords through CI secrets. Adjust the Gradle task and APK path for the project. Configure the public `ANDROID_DEBUG_SIGNER_SHA256` and `ANDROID_DEBUG_APPLICATION_ID` repository variables from the trusted signing record.

```yaml
- name: Build and verify APK
  shell: bash
  env:
    KEYSTORE_BASE64: ${{ secrets.ANDROID_DEBUG_KEYSTORE_BASE64 }}
    EXPECTED_SIGNER: ${{ vars.ANDROID_DEBUG_SIGNER_SHA256 }}
    EXPECTED_VERSION_CODE: ${{ vars.ANDROID_DEBUG_VERSION_CODE }}
    EXPECTED_APP_ID: ${{ vars.ANDROID_DEBUG_APPLICATION_ID }}
  run: |
    set -euo pipefail
    : "${KEYSTORE_BASE64:?Configure the original debug keystore as an Actions secret}"
    : "${EXPECTED_SIGNER:?Configure the expected certificate SHA-256}"
    : "${EXPECTED_APP_ID:?Configure the expected debug application ID}"
    : "${EXPECTED_VERSION_CODE:?Configure the expected version code for this build}"
    umask 077
    ANDROID_USER_HOME=$(mktemp -d "$RUNNER_TEMP/android-user.XXXXXX")
    export ANDROID_USER_HOME
    trap 'rm -rf -- "$ANDROID_USER_HOME"' EXIT
    printf '%s' "$KEYSTORE_BASE64" | base64 --decode > "$ANDROID_USER_HOME/debug.keystore"
    test -s "$ANDROID_USER_HOME/debug.keystore"
    unset KEYSTORE_BASE64
    ./gradlew --no-daemon signingReport assembleDebug
    apk=app/build/outputs/apk/debug/app-debug.apk
    # Set ANDROID_BUILD_TOOLS to the installed SDK build-tools directory in CI.
    certs=$("${ANDROID_BUILD_TOOLS:?Set the SDK build-tools directory}/apksigner" verify --print-certs "$apk")
    signer=$(sed -n 's/^Signer #[0-9][0-9]* certificate SHA-256 digest: //p' <<< "$certs")
    if [[ "$signer" != "$EXPECTED_SIGNER" ]]; then
      printf 'Unexpected APK signer: %s (expected %s)\n' "$signer" "$EXPECTED_SIGNER" >&2
      exit 1
    fi
    badging_tool="${APK_BADGING_TOOL:-$ANDROID_BUILD_TOOLS/aapt}"
    badging=$("$badging_tool" dump badging "$apk")
    package=$(sed -n '/^package:/p' <<< "$badging")
    grep -Fq "name='$EXPECTED_APP_ID'" <<< "$package"
    grep -Fq "versionCode='$EXPECTED_VERSION_CODE'" <<< "$package"
    minimum_sdk=$(grep -E "^(sdkVersion|minSdkVersion):'[0-9]+'$" <<< "$badging")
    if ! grep -q '^native-code:' <<< "$badging"; then
      entries=$(unzip -Z1 "$apk")
      if grep -Eq '^lib/[^/]+/[^/]+[.]so$' <<< "$entries"; then
        printf 'Native libraries are present but badging omitted their ABIs.\n' >&2
        exit 1
      fi
    fi
    {
      printf 'Source commit (checkout): %s\n' "$(git rev-parse HEAD)"
      printf 'Workflow run: %s/%s/actions/runs/%s (attempt %s)\n' \
        "$GITHUB_SERVER_URL" "$GITHUB_REPOSITORY" "$GITHUB_RUN_ID" "$GITHUB_RUN_ATTEMPT"
      sha256sum "$apk"
      printf '%s\n' "$package" "$minimum_sdk"
      sed -n '/^native-code:/p' <<< "$badging"
      if ! grep -q '^native-code:' <<< "$badging"; then
        printf 'Native ABIs: none\n'
      fi
      printf 'Signer SHA-256: %s\n' "$EXPECTED_SIGNER"
    } >> "$GITHUB_STEP_SUMMARY"
```

Check the selected variant's store and certificate in `signingReport`. Set `ANDROID_BUILD_TOOLS` in the job environment. Optionally, set `APK_BADGING_TOOL` to the path to `aapt2`. Supply the expected version code from the project's versioning process. If the project pins the version name separately, verify the version name.

Check that the workflow checks out the intended commit. Upload the APK from the path in the summary. Store the expected fingerprint as lowercase hexadecimal without separators. Put the publishing or artifact upload step after verification so a failed signing check stops distribution. [GitHub Actions secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)

## 4. Record the expected signing fingerprint

To establish the trusted fingerprint, run this command once on a known-good APK.

```sh
"$ANDROID_BUILD_TOOLS/apksigner" verify --print-certs "$TRUSTED_APK" \
  | awk '/^Signer #1 certificate SHA-256 digest:/ {print $NF}'
```

For the single-signer example, confirm verification succeeded and the output is one 64-character lowercase hexadecimal digest with no separators. Store the digest in the app repository's `AGENTS.md` or build documentation as `ANDROID_DEBUG_SIGNER_SHA256`. Use this value in CI as described in the [GitHub Actions example](#github-actions-example).

## 5. Verify the APK before installing

Before running `adb install`, apply these checks to the local build output or downloaded CI artifact. For a local build, record the SHA-256. Verify that the APK is the output of the Gradle task you just ran. For a download, compare the SHA-256 with the trusted build's recorded checksum. Verify the source commit and workflow run.

```sh
# 1. Checksum (macOS: shasum -a 256; PowerShell: Get-FileHash -Algorithm SHA256)
sha256sum "$APK_PATH"

# 2. Package identity and version
"$ANDROID_BUILD_TOOLS/aapt" dump badging "$APK_PATH" \
  | grep -E "^package:|^sdkVersion:|^minSdkVersion:"

# 3. Signer certificate
"$ANDROID_BUILD_TOOLS/apksigner" verify --print-certs "$APK_PATH"

# 4. Architecture compatibility
"$ANDROID_BUILD_TOOLS/aapt" dump badging "$APK_PATH" \
  | sed -n '/^native-code:/p'
```

If `aapt` is unavailable, use `aapt2 dump badging`. Build Tools 35.0.0 reported `sdkVersion:` with `aapt` and `minSdkVersion:` with `aapt2`.

Before installation, confirm all four conditions.

- SHA-256 is recorded and matches the trusted build's checksum for downloads.
- Package name and version match the expected values.
- Signer SHA-256 matches the expected fingerprint.
- Minimum SDK and any native ABIs are compatible with the target TV device. If the APK contains no native libraries, no native ABI match is required. If badging omits SDK or ABI information unexpectedly, inspect the manifest or APK contents before proceeding.

On any mismatch, stop. Report the mismatch. Do not install an artifact that fails any check.

### Verification when deployment occurs on the TV

If the installation host lacks SDK tools, use trusted CI or a trusted SDK host for verification. Verify package, version, architecture and signer. Record the verified APK SHA-256 with its immutable URL. Before installation, compare the downloaded bytes against that checksum.

The APK checksum and signing certificate fingerprint are distinct. If trusted verification evidence is missing, stop. Never transfer signing keys or CI secrets to the TV or intermediary.

## 6. Google Play artifact verification

Before upload, record the following details.

- AAB path and SHA-256.
- Source commit.
- Workflow run, if applicable.
- Package, version code and name.
- Expected upload certificate SHA-256.
- Intended Play track.

Validate the bundle with the project's bundle tooling. Inspect its base manifest for package and version. Verify the bundle signature. Compare the upload certificate against the trusted Play Console record. Use the app signing certificate from Play Console when verifying the build delivered to the TV. See [Play App Signing](https://developer.android.com/studio/publish/app-signing) and the [release checklist](release-checklist.md#google-play-gates).

## 7. Upgrade test with existing data

After an authorized in-place update by any supported method, check the following results.

- The app launches without a crash or forced setup flow.
- The user stays signed in.
- If the app supports playback progress and position, the app retains both values.
- The app retains user settings, such as audio track preference and subtitle language.

A successful package replacement alone is not proof of data compatibility.
