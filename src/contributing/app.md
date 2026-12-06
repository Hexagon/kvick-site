---
title: "The app"
parent: Contributing
nav_order: 2
description: "How to contribute code to Kvick: the shared engine in core/, the Android and Windows apps, how to build and test them, and the principles a change must follow."
---

# Contributing to the app

The app and the engine live in [kvick](https://github.com/Hexagon/kvick), one repository with three parts:

| Folder | What | Built with |
| ------ | ---- | ---------- |
| `core/` | The engine: rules, matching, ranking, learning. Shared by every app. | Kotlin Multiplatform (JVM, Android, JS) |
| `android/` | The Android app, in two builds: `play` (with Gemini Nano) and `foss` (no Google code) | Kotlin, Jetpack Compose |
| `desktop/` | The Windows app (preview), in the tray with a global shortcut | Compose Multiplatform |

`rules/` is a copy of [kvick-rules](https://github.com/Hexagon/kvick-rules). Do not change it in kvick: change the
pack there (see [Rule packs](/contributing/rules/)) and run `scripts/sync-rules.sh`.

The plan behind the app is in `docs/plan/` (in Swedish) and what is next in `ROADMAP.md`; the roadmap is
summarized on [Roadmap](/roadmap/).

## Build and test

You need JDK 21 and the Android SDK (`ANDROID_HOME`, or `sdk.dir` in `local.properties`).

```sh
./gradlew :core:jvmTest                     # the engine, and every example of every pack
./gradlew :android:app:assemblePlayDebug    # the Android app
./gradlew :desktop:run                      # the Windows app from source (on Linux too, without the shortcut)
```

Before you open a pull request, run what CI runs:

```sh
./gradlew :core:jvmTest :core:compileKotlinJs :android:app:lintPlayDebug :android:app:lintFossDebug \
  :android:app:assemblePlayDebug :desktop:test
```

The Windows packages (`:desktop:packageMsi`) can only be built on Windows; CI does that on every push.

## Principles

A change is easier to accept when it follows these:

- **Fast first.** Nothing slow between a keystroke and the list of results: no network, no disk, no model.
- **On the device.** No data leaves the device unless the user chose it, and only for what a rule is for (such as
  the GitHub API for `gh`). No analytics.
- **The engine is shared.** `core/` has no Android or other platform dependencies. A feature in `core/` works in
  both apps; what is platform specific (opening, apps, settings pages, timers) is done in `android/` and `desktop/`,
  with the same behavior where possible.
- **The model is a helper.** The on-device model runs only after Enter, when the rules gave no clear answer, and only
  as `docs/local-inference.md` describes. A new use of it is discussed in an issue first.
- **`foss` stays free of Google code**, so it can be on F-Droid.
- **No new permissions or dependencies** without an issue first. Permissions such as reading contacts or all apps
  are a decision, not a detail.
- **Tests.** New behavior in `core/` comes with tests in `core/src/commonTest`.
- **Changelog.** User-visible changes get a line under *Unreleased* in `CHANGELOG.md`; the release notes are
  written from it.

The app is [GPL-3.0-or-later](/contributing/licenses/).
