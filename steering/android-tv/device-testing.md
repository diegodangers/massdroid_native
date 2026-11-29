# Android TV — Device testing

Read this document before conducting any TV build test or release smoke test.

## 1. Device matrix

Each app repository must declare its own supported matrix. As a minimum, test against:

| Slot | Description |
|---|---|
| Oldest supported | Physical device or emulator at the app's `minSdkVersion` |
| Current Android TV | Physical device at a recent stable Android TV / Google TV release |
| Low-memory physical | Physical TV or streaming device with ≤ 2 GB RAM |
| Emulator (quick checks) | Android TV AVD for fast iteration; not a substitute for physical-device sign-off |

Add rows for 32-bit or 64-bit-specific devices when the app bundles native libraries. Record the actual device model, Android version, and architecture for each test run.

## 2. Remote-navigation regression checklist

All core functions must work with a physical remote (five-way D-pad + Back). Screenshots are not proof of navigation; run through the checklist on the device with the remote.

**Focus basics**
- [ ] Every screen has a sensible initial focused element when first opened.
- [ ] Focus is restored to the previously focused item when returning from a details screen.
- [ ] Focus is restored when dismissing a dialog or overlay.
- [ ] No focus trap in scrolling lists, grids, or carousels.
- [ ] Clear visual distinction between focused, selected, and disabled states.
- [ ] All interactive elements have an accessible label (content description) for icon-only controls.

**D-pad edge cases**
- [ ] Rapid D-pad presses do not break focus or trigger duplicate actions.
- [ ] Long-held D-pad presses work correctly (e.g., fast-scroll, seek).
- [ ] Focus after asynchronous content loads, refreshes, or item removal lands on a logical element.
- [ ] Returning from a detail screen restores both the focused item and the scroll position.

**Dialog, player, and keyboard**
- [ ] Focus enters and leaves dialogs correctly; backdrop is not focusable.
- [ ] Player controls receive focus on D-pad press; overlay dismisses cleanly.
- [ ] On-screen keyboard is fully navigable; focus returns to the triggering field on dismiss.
- [ ] Back during a loading state, an error screen, or with an overlay open behaves correctly.

**Back stack**
- [ ] Back dismisses the current overlay or returns to the previous screen at every level.
- [ ] Back from the app's root screen reaches the TV Home screen (not a blank screen or crash).
- [ ] Back does not navigate to an unexpected screen after process recreation.

**Completeness**
- [ ] All core user flows are completable using only the D-pad and Back (no touch, mouse, or Menu button required).

For critical paths, automate D-pad navigation tests where practical and run them on every release candidate.

## 3. Lifecycle and playback acceptance criteria

Test these scenarios explicitly. For each, record pass/fail and the device/version.

**App lifecycle**
- [ ] Home → return: app resumes to the same screen and content position.
- [ ] Standby → wake: app recovers without a crash or forced restart.
- [ ] Process death → relaunch: app restores state correctly or starts cleanly from the launcher.
- [ ] Back to background and return during active playback: audio and video state is consistent.

**Audio and playback**
- [ ] Audio-focus loss (phone call, notification) pauses or ducks playback; focus regained resumes correctly.
- [ ] Output-device change (HDMI ARC switch, Bluetooth connect/disconnect) handles gracefully.
- [ ] Remote play/pause and seek events are not duplicated or dropped.
- [ ] Network interruption during playback: buffering indicator shown, retry attempted, app does not crash.
- [ ] Buffering recovery: playback resumes from the correct position without restarting.
- [ ] Subtitle/audio-track selection persists across seeks and returns from background.
- [ ] Preferred subtitle/audio-track restored on next launch where the app supports it.
- [ ] Unsupported or unavailable media shows an actionable error (not a silent failure or crash).

**Ambient Mode**
- [ ] Ambient Mode (screensaver) is blocked during active video playback.
- [ ] Ambient Mode is not blocked indefinitely while the app is idle.

**Conditional — test only if the app supports the feature:**
- [ ] DRM-protected content: license acquisition and playback verified end-to-end.
- [ ] Live streams: seek-to-live, live edge, and restart-from-beginning where supported.
- [ ] HDR: HDR mode engaged on a compatible display; correct HDR metadata set.
- [ ] Surround sound: passthrough or decoded audio verified on a surround-capable output.
- [ ] Frame-rate switching: display switches to match content frame rate on compatible hardware.

## 4. Performance gate

Test performance on the **optimized/release build** (or at minimum `minifyEnabled true`). Debug builds are not representative of release performance.

| Metric | Measurement method | Project target |
|---|---|---|
| Cold start to interactive | `adb shell am start -W` | Define per project |
| Browse responsiveness | Manual: scroll through a full content row | No visible jank at 60 fps |
| Image loading memory | Android Profiler: heap during heavy browse | No OOM; no progressive regression |
| Playback stability | 10-minute playback: frame drops, rebuffers | Define per project |

Replace "Define per project" with an actual number in the app repository's `AGENTS.md` or build documentation.

## 5. Google Play submission checks

Review these before submitting to Google Play. Keep the list dated; policy changes frequently.

**As of 2025 — verify against [current TV app quality](https://developer.android.com/develop/adaptive-apps/quality-guidelines/tv-app-quality) before every submission:**
- `minSdkVersion` ≤ 31.
- Distributed as Android App Bundle (`.aab`), not APK.
- Both 32-bit (`armeabi-v7a` or `x86`) and 64-bit (`arm64-v8a` or `x86_64`) architectures included where native libraries are present.
- 16 KB memory page-size compliance required from August 1, 2026 for apps with native libraries.
- TV launcher activity declared with `LEANBACK_LAUNCHER` intent filter.
- `android.hardware.touchscreen` declared as `required="false"`.
- TV banner provided (`android:banner` attribute).
- Required listing assets uploaded (TV screenshots, feature graphic).

For native libraries and bundled SDKs, explicitly verify architecture and page-size compliance. Do not assume a third-party SDK complies; check its release notes or contact the vendor.

## 6. Deployment preflight and installation routes

Prefer direct TV SSH (Termux or another approved environment) with authorized local ADB; use an interactive Android package installer only with user confirmation, and retain Home Assistant/external ADB as fallback. SSH access alone does not grant package installation privileges. Confirm authorization, SSH host identity, device identity, Android version, architecture, storage, tools, and actual debugging endpoint before installation. Keep hosts, credentials and pairing codes outside source control.

Verify the intended workflow, source commit, immutable APK publication URL, file SHA-256, package ID, version and signer before installation. Trusted CI or a trusted SDK host may verify package and signer; the deployment host must match the trusted file checksum. Preserve the installed package ID and original signing key; use in-place replacement only. Stop on checksum, signature, package or version incompatibility; never uninstall, clear data, force downgrade or weaken security as a workaround. Fall back only for connectivity, tool or permission limitations. Report installation, launch and data retention separately.

### Direct TV SSH (preferred)

Connect using `ssh -p SSH_PORT TV_USER@TV_HOST` with the configured private connection details. Termux commonly uses 8022; verify rather than assume.

Run read-only preflight:

```sh
id
getprop ro.product.model
getprop ro.build.version.release
getprop ro.build.version.sdk
getprop ro.product.cpu.abilist
df -h "$HOME"
for tool in curl sha256sum adb termux-open pm; do command -v "$tool"; done
getprop service.adb.tcp.port
getprop persist.adb.tcp.port
```

A normal Termux UID cannot silently install packages merely because pm exists. Confirm the installed package, version and signer against trusted records before updating. Obtain the immutable URL and checksum from the successful workflow summary (or independently verified publication evidence).

```sh
APK_URL='PINNED_APK_URL'
APK_SHA256='EXPECTED_APK_SHA256'
mkdir -p "$HOME/deployments"
APK="$HOME/deployments/app-debug.apk"
curl -fL --retry 3 "$APK_URL" -o "$APK" &&
printf '%s  %s\n' "$APK_SHA256" "$APK" | sha256sum -c -
```

Stop on failure. If local ADB is available, use the confirmed local endpoint (pair with approval if required; do not assume port 5555):

```sh
TV_ADB='127.0.0.1:ADB_PORT'
APP_ID='EXPECTED_APP_ID'
adb connect "$TV_ADB" &&
[ "$(adb -s "$TV_ADB" get-state)" = device ] &&
adb -s "$TV_ADB" shell id &&
adb -s "$TV_ADB" shell pm path "$APP_ID"
```

After confirming target identity, permissions and artifact compatibility:

```sh
adb -s "$TV_ADB" install -r "$APK" &&
adb -s "$TV_ADB" shell dumpsys package "$APP_ID" |
grep -E 'versionCode=|versionName=|lastUpdateTime='
```

Alternatively, if supported, open the verified APK with `termux-open --content-type application/vnd.android.package-archive "$APK"`. Obtain approval before changing Install unknown apps permissions and require on-screen confirmation. Opening the installer is not proof of installation.

### Home Assistant SSH fallback

Use the same verified APK and checksum from an authorized Home Assistant shell with ADB:

```sh
APK_URL='PINNED_APK_URL'
APK_SHA256='EXPECTED_APK_SHA256'
TV_ADB='TV_HOST:ADB_PORT'
APK=$(mktemp /tmp/tv-apk.XXXXXX) || exit 1
trap 'rm -f "$APK"' EXIT
curl -fL --retry 3 "$APK_URL" -o "$APK" &&
printf '%s  %s\n' "$APK_SHA256" "$APK" | sha256sum -c - &&
adb connect "$TV_ADB" &&
[ "$(adb -s "$TV_ADB" get-state)" = device ] &&
adb -s "$TV_ADB" install -r "$APK"
```

Confirm target identity before replacement. Verify installed version, launch, navigation, playback and retained data. Remove temporary APKs after verification. Report exact errors and unperformed checks; never use fallback to bypass artifact or signing failures.
