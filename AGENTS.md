# Android TV fork

<!-- steering-last-checked: 2026-12-21T14:21:00Z -->

Read the [Android TV steering](steering/android-tv/AGENTS.md) before work on the app.
In T3 Code, follow the [T3 guidance](steering/t3-code/AGENTS.md) and [model routing](steering/t3-code/model-routing.md).

The TV app is `:atv` and depends on `:core` and `:ui-shared`. Use `:atv:assembleGithubDebug` for a sideload test build. See [build prerequisites and APK paths](CONTRIBUTING.md). CI uses the checked-in test keystore in [build.yml](.github/workflows/build.yml). Its certificate SHA-256 is `a4780ecb7dc1eedf5fe25e5792b377a22a83d8497a4af6e8369b0599f7dd0c85`.

Steering imported from [diegodangers/steering-files](https://github.com/diegodangers/steering-files/tree/e91c7451b7d272e1dcf7199ac7f63ea7c16b69fd).
