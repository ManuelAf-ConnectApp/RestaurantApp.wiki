# RestaurantApp Wiki

> Content intended to be pasted into the repository's GitHub Wiki `Home` page
> (`https://github.com/ManuelAf-ConnectApp/RestaurantApp/wiki`), or used as a base when
> cloning `RestaurantApp.wiki.git` and splitting it into standalone pages (one per `##`
> section in this document). Keep it in sync with `README.md`: the README is the quick entry
> point for anyone cloning the repository, while this Wiki is the extended reference
> (architecture, decisions, troubleshooting).

## Table of contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Modules and dependency graph](#modules-and-dependency-graph)
- [Technology stack](#technology-stack)
- [Code quality](#code-quality)
- [Getting started](#getting-started)
- [Release pipeline](#release-pipeline)
- [Troubleshooting](#troubleshooting)
- [Specs glossary](#specs-glossary)

## Overview

RestaurantApp is a **Kotlin Multiplatform (KMP)** project using **Clean Architecture** + **MVI
(Model-View-Intent)**, targeting **Android** and **iOS** with **Compose Multiplatform** as its
shared UI layer. Its goal is to demonstrate a scalable, maintainable cross-platform
architecture, with a single codebase for most of the logic.

## Architecture

The project follows Clean Architecture, split into one Gradle module per feature/layer
(`specs/002-feature-modularization`, `specs/003-decentralize-domain-data-di`) instead of four
monolithic modules. The allowed dependency graph is enforced at build time — see
[Modules and dependency graph](#modules-and-dependency-graph).

### 1. `:domain` — pure business logic
- Pure Kotlin: no platform-specific code and no dependencies on other layers.
- **Models**: data structures used throughout the app (for example, `User`).
- **Repositories**: interface definitions for data operations.
- **Use cases**: one class per business rule (`LoginUseCase`, `RegisterUseCase`, …).

### 2. `:core:*` — cross-cutting infrastructure
Platform-oriented building blocks with no business logic of their own. They may only depend on
`domain`; they are depended on by `data:*`/`composeApp` (never directly by `feature:*`, except
for `:core:mvi`):
- **`:core:network`** — shared Ktor `HttpClient` configuration.
- **`:core:storage`** — secure KVault-backed key/value storage.
- **`:core:database`** — SQLDelight `SqlDriver` factory backing the offline cache.
- **`:core:analytics`** — Android/iOS Sentry bridge (`initSentry`, `trackEvent`, `setTag`).
- **`:core:mvi`** — shared MVI contracts (`State`/`Intent`/`Effect`/`ViewModel`) used to build
  each `feature:*` screen.

### 3. `:data:*` — infrastructure, one module per domain
Each module owns its repository implementation(s), data sources, and mappers, and may only
depend on `domain` and `core:*` — never on another `data:*` module:
- **`:data:auth`** — Ktor-backed login, registration, and password recovery, plus
  KVault-backed session persistence.
- **`:data:orders`** — offline-first order repository: it serves local SQLDelight cache first,
  then refreshes it from the network in the background.
- **`:data:analytics`** — analytics-consent storage and a `:core:analytics`-backed
  `AnalyticsReporter` implementation.

This project does not deploy or connect to a backend itself; `AuthService`'s `baseUrl` is
injected through DI and is expected to point to a real backend when one exists. HTTP/Ktor
exceptions are mapped to the typed sealed `domain.model.AuthError` hierarchy.

### 4. `:presentation` — shared UI shell
Cross-feature navigation (`NavigationRoute`/`NavigationScreen`) and the top-level `MainScreen`/
`MainViewModel` that hosts it. It only depends on `domain` and `commonResources`.

### 5. `:feature:*` — one module per screen/flow
`splash`, `login`, `register`, `forgot_password`, `home`, `settings`, `profile`,
`edit_profile`, `orders`, `privacy_policy` — each is a self-contained MVI screen
(`State`/`Intent`/`Effect`/`ViewModel`/Composable) with its own Koin module. Each `feature:*`
only depends on `domain`, `commonResources`, and `core:mvi` — never on another `feature:*` or
directly on any `data:*` module.

### 6. `:commonResources`
Shared strings and design tokens (`TokenResources`), consumed by every `feature:*` module and
by `presentation`.

### 7. `:composeApp` and `:androidApp` — platform entry points

`:composeApp` owns the KMP composition, wires every `data:*`/`feature:*` Koin module (`di.kt`),
and exposes the iOS framework with its `ViewController`. `:androidApp` is the Android launcher,
containing the `Activity`, manifest, and packaging, and only depends on `:composeApp`.

## Modules and dependency graph

The graph above is not merely a convention — `specs/013-enforce-module-boundaries` added a
`verifyModuleBoundaries` build task (with rules defined once in
`build-logic/src/main/kotlin/restaurantapp/convention/ModuleBoundaries.kt`) which runs as part of
`./gradlew check`/`build`. It fails the build, naming the exact offending module and prohibited
dependency, whenever a module adds a project dependency outside its permitted layer (for example,
a `feature:*` module directly depending on `data:*`).

```
domain
  ├── core:network / core:storage / core:database / core:analytics / core:mvi
  │     └── data:auth / data:orders / data:analytics / data:settings
  ├── presentation (+ commonResources)
  └── feature:* (+ commonResources, core:mvi)

composeApp ── depends on everything above (the only "root" module)
```

## Technology stack

| Area | Technology |
|---|---|
| Language | Kotlin |
| UI | [Compose Multiplatform](https://www.jetbrains.com/lp/compose-multiplatform/) |
| Dependency injection | [Koin](https://insert-koin.io/) |
| Concurrency | Kotlin Coroutines & Flow |
| Navigation | Navigation3 (`androidx.navigation3`, via `org.jetbrains.androidx.navigation3`) |
| State management | MVI (Model-View-Intent) |
| Networking | [Ktor Client](https://ktor.io/) (OkHttp engine on Android, Darwin on iOS) |
| Secure storage | [KVault](https://github.com/Liftric/KVault) (Android Keystore / iOS Keychain) |
| Offline cache | [SQLDelight](https://cashapp.github.io/sqldelight/) — `:core:database` provides the platform `SqlDriver`; every `:data:*` module owns its schema |
| Static analysis | [detekt](https://detekt.dev/), one shared ruleset |
| Code coverage | [Kover](https://github.com/Kotlin/kotlinx-kover), aggregated across modules |
| Crash reporting/analytics | Sentry (Android for now, `specs/011-crash-analytics-reporting`) |

## Code quality

- **Static analysis** — `./gradlew detekt` runs [detekt](https://detekt.dev/) against every
  module using a shared ruleset (`config/detekt/detekt.yml`); each module only maintains its
  own baseline file. CI fails the build on any new finding (`specs/005-static-analysis-ci`).
- **Module boundaries** — enforced at build time as part of `./gradlew check`/`build`; see
  [Modules and dependency graph](#modules-and-dependency-graph)
  (`specs/013-enforce-module-boundaries`).
- **Code coverage** — `./gradlew koverHtmlReport` (or `koverXmlReport`) aggregates line
  coverage for every module with tests into one report, published as a downloadable CI artifact
  on every run (`specs/014-code-coverage-tooling`).

CI (`.github/workflows/ci.yml`) runs build + Android lint + unit tests, both detekt jobs, and
the Kover coverage report on every push/PR; the release jobs described below only start after the
same commit has passed all of them.

## Getting started

### Prerequisites
- Android Studio Ladybug or later.
- Xcode (for iOS development).
- Kotlin Multiplatform plugin.

### Configuration

Set these through `gradle.properties`, `-P<key>=...`, or the equivalent environment variable —
never commit real values:

| Property | Environment variable | Required | Purpose |
|---|---|---|---|
| `connectapp.environment` | — | No (`debug`) | Active environment: `debug`, `staging`, or `release`. |
| `connectapp.authApiBaseUrl.<environment>` | `CONNECTAPP_AUTH_API_BASE_URL` | Yes | Environment-specific backend base URL; `connectapp.authApiBaseUrl` remains as a generic fallback. |
| `connectapp.sentryDsn.<environment>` | `CONNECTAPP_SENTRY_DSN` | No (Sentry remains uninitialized without it) | Environment-specific crash reporting/analytics DSN; `connectapp.sentryDsn` remains as a generic fallback. |

Explicitly specify the environment when building a variant other than `debug`:

```shell
./gradlew :androidApp:assembleStaging -Pconnectapp.environment=staging
```

### Build and run

**Android** — use the `androidApp` run configuration in Android Studio, or run:
```shell
./gradlew :androidApp:assembleDebug
```

**iOS** — open the `iosApp` directory in Xcode and run the project (it uses the `Compile Kotlin
Framework` Run Script, which automatically invokes
`./gradlew :composeApp:embedAndSignAppleFrameworkForXcode`); or use the `iosApp` run
configuration in Android Studio if it is configured.

## Release pipeline

Pushing a tag matching `v*.*.*` (for example, `v1.4.2`) triggers the release jobs in
`.github/workflows/ci.yml` — only after that same commit has passed the existing
build/lint/test/detekt jobs. It requires these repository secrets (Settings → Secrets and
variables → Actions — see `specs/012-release-pipeline-automation/data-model.md`):

| Secret | Platform | Contains |
|---|---|---|
| `ANDROID_KEYSTORE_BASE64` | Android | Signing `.jks`/`.keystore`, Base64-encoded |
| `ANDROID_KEYSTORE_PASSWORD` | Android | Keystore password |
| `ANDROID_KEY_ALIAS` | Android | Key alias |
| `ANDROID_KEY_PASSWORD` | Android | Key password |
| `IOS_CERTIFICATE_BASE64` | iOS | Apple distribution certificate (`.p12`), Base64-encoded |
| `IOS_CERTIFICATE_PASSWORD` | iOS | `.p12` password |
| `IOS_PROVISIONING_PROFILE_BASE64` | iOS | `.mobileprovision`, Base64-encoded |
| `IOS_TEAM_ID` | iOS | Apple Developer Team ID |

Without them, the corresponding release job immediately fails and names the missing secret — it
never falls back to a broken or unsigned build.

## Troubleshooting

Real issues encountered while working on this repository, and how they were resolved.

### `Timeout waiting to lock execution history cache` when starting Gradle

**Symptom**: Gradle fails to start with
`Timeout waiting to lock execution history cache (.../executionHistory)`, pointing to an
`Owner PID` different from the current process.

**Cause**: an orphaned Gradle daemon (often started by Android Studio) is still running and
holds the lock.

**Fix**:
```shell
./gradlew --stop      # stops daemons gracefully
./gradlew --status    # confirms they are STOPPED
# If the process remains in `ps` after --stop, it is safe to kill (it is already marked STOPPED)
kill <PID>
```

### iOS: `Undefined symbol: _sqlite3_bind_blob` (and similar `_sqlite3_*` symbols) when linking in Xcode

**Symptom**: the `ComposeApp` framework compiles successfully with `./gradlew
:composeApp:linkDebugFrameworkIosSimulatorArm64`, but Xcode fails while linking the final `.app`
with undefined `_sqlite3_*` symbols — only when building *from Xcode*, not with Gradle alone.

**Root cause**: `composeApp`/`core:database`/`data:auth`/`data:orders` build their iOS framework
as a **static framework** (`isStatic = true`). With a static framework, the `-lsqlite3` flag in
`linkerOpts` (on the Gradle side, required because SQLDelight's native driver / touchlab-sqliter
links against the system `libsqlite3`) is only retained as an auto-linking hint *inside* the
framework — Xcode must explicitly pick it up, and this project did not have an `OTHER_LDFLAGS`
entry or a "Link Binary With Libraries" phase in the `.xcodeproj` to do so.

**Fix**: add `-lsqlite3` to `OTHER_LDFLAGS` in the Debug and Release configurations of the
`iosApp` target, in `iosApp/iosApp.xcodeproj/project.pbxproj`.

If the error persists after applying the fix, suspect a stale cache: clean
`~/Library/Developer/Xcode/DerivedData/<project>-*` and run `./gradlew clean` before rebuilding
in Xcode.

### A `%s` placeholder in `strings.xml` is not replaced (the literal `%s` appears on screen)

**Symptom**: a formatted string such as `"You clicked %s"` is displayed as-is, without
substituting the argument — on both Android and iOS (shared code, same behavior on both
platforms).

**Root cause**: the shared `org.jetbrains.compose.resources` library (not Android's native
`androidx.compose.ui.res`) implements its own string formatter, which **only recognizes
positional placeholders**:
```kotlin
// components-resources, StringResourcesUtils.kt
private val SimpleStringFormatRegex = Regex("""%(\d+)\$[ds]""")
```
A `%s` without an index never matches that regex, so it is never substituted.

**Fix**: always use `%1$s`, `%2$d`, etc. (with an explicit index) in any
`composeResources/values*/strings.xml` consumed through `stringResource(resource, *args)`.

### iOS: abrupt screen transitions / visual overlap

**Symptom**: on Android, `NavDisplay` (Navigation3) animates smoothly between screens; on iOS,
the change is abrupt, sometimes with both screens visible for one frame.

**Root cause (confirmed)**: enabling the **"Reduce Motion"** accessibility setting on the iOS
simulator/device sets the animation-duration scale factor to `0`
(`MotionDurationScaleImpl` reads `UIAccessibilityIsReduceMotionEnabled()`), eliminating the
duration of *all* Compose Multiplatform animations on iOS — including the default `NavDisplay`
transitions (which already include an iOS-specific 500 ms slide + "veil" effect) and
`ModalBottomSheet`. This is a known upstream issue: JetBrains YouTrack **CMP-10284**.

**Mitigation applied in this project**: `presentation/.../MainScreen.kt` displays a full-screen
loader (`CircularProgressIndicator` over an opaque background) for ~1s after each route change,
**only on iOS** (`platform() == "iOS"`), masking the abrupt transition regardless of the system
setting. Android is untouched — it already animated correctly.

**Do not force or ignore this setting in code**: "Reduce Motion" is a legitimate accessibility
preference for real users; it should not be disabled through animation workarounds that
contradict it.

## Specs glossary

This repository uses a `specs/NNN-descriptive-name` convention to trace why each infrastructure
piece exists. References mentioned on this page:

| Spec | What it introduced |
|---|---|
| `002-feature-modularization` | Initial split into feature modules |
| `003-decentralize-domain-data-di` | DI declared by each `data:*`/`feature:*` module, not centralized |
| `005-static-analysis-ci` | detekt + per-module baseline in CI |
| `007-persist-apply-appearance-notifications` | Dark mode / notification persistence |
| `008`–`014` | 8 additional iOS-targeting modules (`core:*`, `data:analytics`, `feature:edit_profile`, `feature:privacy_policy`) |
| `011-crash-analytics-reporting` | Opt-in Sentry integration |
| `012-release-pipeline-automation` | Tag-triggered signed Android/iOS release pipeline |
| `013-enforce-module-boundaries` | `verifyModuleBoundaries` task |
| `014-code-coverage-tooling` | Kover coverage aggregation |
