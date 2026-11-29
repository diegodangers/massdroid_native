# Building MassDroid for Android TV

Use JDK 17 or later (CI uses 21), Android SDK Platform 36, NDK 27.3.13750724, and CMake 3.22.1. Set `ANDROID_HOME` or use an Android Studio-generated `local.properties` pointing to your SDK.

Build a sideload test APK and run the shared tests:

```sh
./gradlew :atv:assembleGithubDebug :core:testDebugUnitTest
```

From PowerShell, invoke the same pinned wrapper:

```powershell
java -classpath gradle/wrapper/gradle-wrapper.jar org.gradle.wrapper.GradleWrapperMain :atv:assembleGithubDebug :core:testDebugUnitTest
```

The APK is written to `atv/build/outputs/apk/github/debug/massdroid-tv-<version>-githubDebug.apk`. The debug application ID is `net.asksakis.massdroidv2.tv.debug`. The APK supports Android 8.0 and later on arm64-v8a, armeabi-v7a, and x86_64.

For release APKs, use `:atv:assembleGithubRelease` or `:atv:assembleFdroidRelease`. Check the [build and signing guide](steering/android-tv/build-and-signing.md) before signing or installing. Describe user-facing changes in [WHATSNEW.md](WHATSNEW.md) for the GitHub release notes.
