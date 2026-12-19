# Android TV — Device testing

Read this document before conducting any TV build test or release smoke test.

## 1. Device matrix

Use the project's supported matrix for release candidates. The following slots are a starting point. For a routine change, use the designated TV and cover the affected flows.

| Slot | Description |
|---|---|
| Oldest supported | Physical device or emulator at the app's `minSdkVersion` |
| Current Android TV | Physical device at a recent stable Android TV / Google TV release |
| Low-memory physical | Physical TV or streaming device with ≤ 2 GB RAM |
| Emulator (quick checks) | Android TV AVD for fast iteration. It is not a substitute for physical-device sign-off |

If the app bundles native libraries, add rows for 32-bit or 64-bit devices as applicable. Record the actual device model, Android version, and architecture for each test run.

## 2. Remote-navigation regression checklist

All core functions must work with a physical remote (five-way D-pad + Back). Screenshots are not proof of navigation. Run through the checklist on the device with the remote.

**Focus basics**
- [ ] When a screen opens, focus starts on an appropriate control.
- [ ] When the user returns from details, the app restores focus to the previous item.
- [ ] When the user dismisses a dialog or overlay, the app restores focus.
- [ ] No focus trap in scrolling lists, grids, or carousels.
- [ ] Clear visual distinction between focused, selected, and disabled states.
- [ ] All interactive elements have an accessible label (content description) for icon-only controls.

**D-pad edge cases**
- [ ] Rapid D-pad presses do not break focus or trigger duplicate actions.
- [ ] Long-held D-pad presses work correctly (e.g., fast-scroll, seek).
- [ ] Focus after asynchronous content loads, refreshes, or item removal lands on a logical element.
- [ ] Returning from a detail screen restores both the focused item and the scroll position.

**Dialog, player, and keyboard**
- [ ] Focus enters and leaves dialogs correctly. The backdrop is not focusable.
- [ ] Player controls receive focus on D-pad press. The overlay dismisses cleanly.
- [ ] On-screen keyboard is fully navigable. Focus returns to the triggering field on dismiss.
- [ ] Back during a loading state, an error screen, or with an overlay open behaves correctly.

**Back stack**
- [ ] Back dismisses the current overlay or returns to the previous screen at every level.
- [ ] Back from the app's root screen reaches the TV Home screen (not a blank screen or crash).
- [ ] Back does not navigate to an unexpected screen after process recreation.

**Completeness**
- [ ] Users can complete all core tasks with only the D-pad and Back (no touch, mouse or Menu button).

Where practical, automate D-pad navigation tests for critical paths. Run these tests on every release candidate.

## 3. Lifecycle and playback acceptance criteria

Test the applicable scenarios for the change or release. For each, record pass/fail and the device/version.

**App lifecycle**
- [ ] After the user returns from Home, the app resumes at the same screen and content position.
- [ ] After wake from standby, the app recovers without a crash or forced restart.
- [ ] After process death and relaunch, the app restores state or starts cleanly from the launcher.
- [ ] When the app returns from the background during playback, the audio and video states remain consistent.

**Audio and playback**
- [ ] Audio-focus loss (phone call, notification) pauses or ducks playback. Playback resumes correctly when focus returns.
- [ ] After an output change (HDMI ARC switch or Bluetooth connection or disconnection), verify the expected audio behavior.
- [ ] The app processes each remote play, pause or seek event exactly once.
- [ ] If the network fails during playback, the app shows a buffering indicator. The app retries without a crash.
- [ ] After buffering, playback resumes at the correct position without a restart.
- [ ] Subtitle/audio-track selection persists across seeks and returns from background.
- [ ] Where supported, the app restores the preferred subtitle and audio track at the next launch.
- [ ] Unsupported or unavailable media shows an actionable error (not a silent failure or crash).

**Ambient Mode**
- [ ] During active video playback, the app blocks Ambient Mode (screensaver).
- [ ] While idle, the app does not block Ambient Mode indefinitely.

**Test only the features that the app supports.**
- [ ] For DRM-protected content, the app acquires a license and plays the content end to end.
- [ ] For live streams, verify live edge, seek-to-live and restart-from-beginning where supported.
- [ ] On a compatible display, verify HDR mode and the correct HDR metadata.
- [ ] On a surround-capable output, verify passthrough or decoded surround sound.
- [ ] On compatible hardware, the display switches to the content frame rate.

## 4. Performance gate

If the change affects performance or a project release gate requires measurement, measure performance. Use an optimized release or release-like build. Record the device and build.

| Metric | Measurement method | Project target |
|---|---|---|
| Cold start | Measure time to full display using `reportFullyDrawn()` when the app signals readiness. Otherwise report time to initial display. | Define per project |
| Browse responsiveness | Capture frame timings for a defined scroll interaction. Record manual observations separately. | Define per project |
| Image loading memory | Android Profiler: heap during heavy browse | No OOM and no progressive regression |
| Playback stability | 10-minute playback: frame drops, rebuffers | Define per project |

Set numeric targets in the app repository when defining a performance gate. [Android startup timing](https://developer.android.com/topic/performance/issues/launch-time)

## 5. Google Play submission checks

Review these before submitting to Google Play. Keep the list dated. Policy changes frequently.

**Last checked November 29, 2026.** Before each submission, check the [official TV quality criteria](https://developer.android.com/develop/adaptive-apps/quality-guidelines/tv-app-quality). Record the date in the handoff.

- TV-PS: `minSdkVersion` ≤ 31.
- Distributed as Android App Bundle (`.aab`), not APK.
- TV-G6: from August 1, 2026, support both 32-bit and 64-bit architectures and comply with 16 KB page-size requirements. Verify applicable native libraries and SDKs.
- TV launcher activity declared with `LEANBACK_LAUNCHER` intent filter.
- `android.hardware.touchscreen` declared as `required="false"`.
- TV banner provided (`android:banner` attribute).
- Required listing assets uploaded (TV screenshots, feature graphic).

For native libraries and bundled SDKs, explicitly verify architecture and page-size compliance. Do not assume a third-party SDK complies. Check its release notes or contact the vendor.

## 6. Local ADB installation and deployment fallbacks

Confirm installation is authorized under [AGENTS.md](AGENTS.md#authorize-and-sequence-app-changes) before deploying.

1. Identify the designated TV. Run `adb devices -l` on the development machine. If the target is unclear, ask the user to choose a TV at the beginning of the chat.

   For network ADB, use the TV's configured endpoint with `adb connect TV_HOST:ADB_PORT`. If wireless debugging requires pairing, use the pairing endpoint on the TV. After pairing, connect to the separate debugging endpoint. Keep endpoints and pairing codes out of source control.
2. Confirm with `adb -s TV_SERIAL get-state` that the selected TV is online and authorized. Use `adb -s TV_SERIAL shell getprop` to verify its model, SDK level and supported ABIs. Check available space with `adb -s TV_SERIAL shell df -h /data`. Use the serial reported by `adb devices -l` for every device command.
3. Use the intended locally built APK or a verified trusted CI APK of the same changes. Verify its package, version, signer, SDK and ABI compatibility using [build-and-signing.md](build-and-signing.md). For upgrades, check the installed package, version and signer before installing.
4. Run `adb -s TV_SERIAL install -r APK_PATH` with the verified APK. If the project produces split APKs, use its documented procedure to install the compatible split set on the same serial. On installation failure, report the error and follow the recovery rules in [AGENTS.md](AGENTS.md).
5. Inspect `adb -s TV_SERIAL shell dumpsys package APP_ID` to verify the installed version. Launch the TV launcher activity. Check for startup errors. Run the applicable smoke tests. For an upgrade, verify retained app data where applicable.

If the development machine cannot use direct ADB, use the procedures below. For a published APK, confirm the intended workflow, commit, immutable publication URL, and trusted checksum before installing. For a locally built APK transferred to another host, verify its checksum after transfer before installation. Preserve the installed package ID and signer. If either is incompatible, stop.

### Direct TV SSH fallback

Connect using `ssh -p SSH_PORT TV_USER@TV_HOST` with the configured private connection details. Termux commonly uses 8022. Verify the configured port.

Run these read-only checks.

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

Stop on failure. If local ADB is available, use the confirmed local endpoint. If pairing requires approval, obtain approval before pairing. Do not assume port 5555.

```sh
TV_ADB='127.0.0.1:ADB_PORT'
APP_ID='EXPECTED_APP_ID'
adb connect "$TV_ADB" &&
[ "$(adb -s "$TV_ADB" get-state)" = device ] &&
adb -s "$TV_ADB" shell id &&
adb -s "$TV_ADB" shell pm path "$APP_ID"
```

After you confirm target identity, permissions and artifact compatibility, install the APK. Check the installed version.

```sh
adb -s "$TV_ADB" install -r "$APK" &&
adb -s "$TV_ADB" shell dumpsys package "$APP_ID" |
grep -E 'versionCode=|versionName=|lastUpdateTime='
```

Alternatively, if supported, open the verified APK with `termux-open --content-type application/vnd.android.package-archive "$APK"`. Before you change Install unknown apps permissions, obtain approval. Require on-screen confirmation. Opening the installer is not proof of installation.

### Home Assistant SSH fallback

From an authorized Home Assistant shell with ADB, use the same verified APK and checksum.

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

Confirm target identity before replacement. Verify installed version, launch, navigation, playback and retained data. Remove temporary APKs after verification. Report exact errors and unperformed checks. Never use a fallback to bypass artifact or signing failures.
