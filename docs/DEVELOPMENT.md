# Development Guide

Practical guide to setting up, building, testing, updating middleware, and adding features in `anytype-kotlin`.

> Related docs: [ARCHITECTURE.md](./ARCHITECTURE.md) · [DESIGN.md](./DESIGN.md) · [Setup_For_Middleware.md](./Setup_For_Middleware.md) · [CONTRIBUTING.md](./CONTRIBUTING.md)

---

## 1. Prerequisites & Local Config

- **JDK 17** (enforced via `jvmToolchain(17)` in root `build.gradle`).
- **NDK `28.1.13356709`** (for `app/src/main/cpp/signal_handler.c`).
- **`github.properties`** in repo root (required to pull `io.anyproto:anytype-heart-android` from GitHub Packages):
  ```properties
  gpr.usr=GITHUB_USER_ID
  gpr.key=GITHUB_PERSONAL_ACCESS_TOKEN
  ```
- **`apikeys.properties`** in repo root:
  ```properties
  amplitude.debug="AMPLITUDE_DEBUG_KEY"
  amplitude.release="AMPLITUDE_RELEASE_KEY"
  sentry_dsn="SENTRY_DSN_KEY"
  ```
- **Android Studio tip**: `protocol` generates very large Kotlin files. Add `idea.max.intellisense.filesize=3500` in *Help → Edit Custom Properties* if IDE indexing struggles.

### Useful `local.properties` Debug Logging Flags
`app/build.gradle` exposes optional logging flags into `BuildConfig`:
- `LOG_FROM_MW_LIBRARY`
- `LOG_MW_INTERACTION`
- `LOG_DASHBOARD_REDUCER`
- `LOG_EDITOR_VIEWMODEL_EVENTS`
- `LOG_EDITOR_CONTROL_PANEL`

---

## 2. Build, Test & CI Commands

From [`Makefile`](../Makefile) and [`.github/workflows/check.yml`](../.github/workflows/check.yml):

```bash
# Build
./gradlew assembleDebug
./gradlew assembleRelease

# Tests (preferred)
make test_debug_all                 # runs ./gradlew testDebugAll -q
make compile_android_test_sources   # compiles instrumentation tests
make pr_check                       # both of the above

# Lint & License check
./gradlew lintDebug
./gradlew :app:licenseeRelease      # strict OSS license allowlist (enforced in CI)

# Analytics in debug builds
make enable_analytics_for_debug
make disable_analytics_for_debug
```

CI (`check.yml`) runs:
1. `./middleware2.sh` to generate properties files
2. `./gradlew :app:licenseeRelease`
3. `make compile_android_test_sources`
4. `make test_debug_all`

### Testing Fixtures
- `:test:utils` — pure JVM test utilities
- `:test:android-utils` — Android/Robolectric helpers
- `:test:core-models-stub` — builders/stubs for `core-models` entities
- Libraries in [`gradle/libs.versions.toml`](../gradle/libs.versions.toml): JUnit 4, Mockito-Kotlin, Turbine, Coroutines Test, Robolectric `4.11.1`, Espresso `3.6.1`.

### Worktree Helpers
The `Makefile` wraps `./scripts/wt.sh` for parallel git worktrees (automatically copies config files):
```bash
make wtlist
make wtnew my-branch
make wtadd existing-branch
make wtrm my-branch
```

---

## 3. Working with Go Middleware (`anytype-heart`)

### Updating to a Released Middleware Version
1. Run `make update_mw` (requires `jq`), which executes:
   - `scripts/mw/update-mw.sh` (download artifacts)
   - `scripts/mw/normalize-imports.sh`
   - `scripts/mw/clean-protos.sh`
2. Verify `.proto` files in `protocol/src/main/proto/` compile.
3. Update `middlewareVersion` in [`gradle/libs.versions.toml`](../gradle/libs.versions.toml).

### Using a Local Custom Middleware `.aar`
See [Setup_For_Middleware.md](./Setup_For_Middleware.md) for Go/NDK build instructions. In short:
1. Place the custom `lib.aar` in `libs/`.
2. Update `version` in `libs/build.gradle` higher than the latest released version.
3. Run `make setup_local_mw` (`./gradlew libs:publishToMavenLocal`).
4. Set `middlewareVersion` in `gradle/libs.versions.toml` to match.

---

## 4. Adding a New Compose-First Feature Module

Follow the established pattern used by `feature-search`, `feature-vault`, `feature-chats`, etc.:

1. **Create `:feature-<name>`**:
   - Register it in [`settings.gradle`](../settings.gradle).
   - Enable `compose = true` (do **not** enable `viewBinding`).
   - Depend only on what you need (`:core-models`, `:domain`, `:core-ui`, `:core-utils`, `:localization`, `:analytics`; omit `:presentation` if not needed).
2. **Structure the module**:
   - `models/` — immutable UI state classes
   - `presentation/` — ViewModel (`StateFlow` for UI state + `Channel` or `SharedFlow` for one-shot events) + concrete `ViewModelProvider.Factory`
   - `ui/` — `@Composable` screens and widgets (use `contentWidthDp()` / `Modifier.halfRowWidth()` — see [DESIGN.md](./DESIGN.md#4-responsive-content-column--wallpaper-backdrop))
   - **Do not** add Dagger components or Fragments inside the feature module.
3. **Wire DI in `app/`**:
   - Define a `*Dependencies` interface extending [`ComponentDependencies`](../app/src/main/java/com/anytypeio/anytype/di/common/ComponentDependencies.kt).
   - Add it to `MainComponent`'s supertype list and bind it in `ComponentDependenciesModule` via `@ComponentDependenciesKey` + `@IntoMap`.
   - Create a `@PerScreen` (or `@PerFeature`) Dagger `@Component(dependencies = [*Dependencies::class])` under `app/src/main/java/com/anytypeio/anytype/di/feature/`.
   - Register a lifecycle holder in [`ComponentManager.kt`](../app/src/main/java/com/anytypeio/anytype/di/common/ComponentManager.kt) and release it on Fragment teardown.
4. **Host in `app/`**:
   - Add a thin Fragment wrapper under `app/src/main/java/com/anytypeio/anytype/ui/` that retrieves the factory via `componentManager()`, renders the Composable via `androidx.fragment.compose.content`, and routes navigation through `findNavController()` / `Navigator`.
   - Add the destination to `app/src/main/res/navigation/graph.xml` (or a nested graph) and, if full-width or wallpaper-backed, update [`ContentColumnWidth.kt`](../app/src/main/java/com/anytypeio/anytype/ui/main/ContentColumnWidth.kt).
5. **Domain layer changes**:
   - Prefer `ResultInteractor<P, R>` / `FlowInteractor<P, R>` (not deprecated `BaseUseCase`) and inject `AppCoroutineDispatchers`.

---

## 5. Conventions

- **PR titles**: `{TASK-ID} {APP AREA} | {Fix|Enhancement|Feature|Design|Documentation} | {Concise description}`
- **Branches**: `{TASK_ID or TASK_NUMBER}-ConciseDescription`
- **CI flag**: `com.anytype.ci=true`
