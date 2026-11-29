# Android TV fork

Read and follow the [Android TV steering](steering/android-tv/AGENTS.md) for build, signing, and device testing. In T3 Code, read and follow the [delegation guidance](steering/t3-code/AGENTS.md) and [model-routing guide](steering/t3-code/model-routing.md) when choosing a model for delegated work.

The TV app is `:atv` and depends on `:core` and `:ui-shared`. Use `:atv:assembleGithubDebug` for a sideload test build. See [build prerequisites and APK paths](CONTRIBUTING.md). CI uses the checked-in test keystore in [build.yml](.github/workflows/build.yml). Its certificate SHA-256 is `a4780ecb7dc1eedf5fe25e5792b377a22a83d8497a4af6e8369b0599f7dd0c85`.

Steering imported from [diegodangers/steering-files](https://github.com/diegodangers/steering-files/tree/45ec4566061ebaa75cf5262c818a6c09f0d595f7).
