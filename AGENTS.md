# AGENTS.md

**Read `docs/` before exploring, planning, or making any changes.**

Start at [`docs/README.md`](./docs/README.md) and consult the relevant document for your task before writing code or running broad searches:

| Task | Read First |
|---|---|
| Architecture, DI (Dagger 2 / `ComponentManager`), navigation, startup, Go middleware, protobuf, event streaming, or storage split | [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) |
| UI changes, Compose vs Views, `core-ui` design system, ViewModels/state (`StateFlow`/`Channel`/legacy `LiveData`), responsive 600dp content column, wallpaper backdrop, or bottom sheets | [`docs/DESIGN.md`](./docs/DESIGN.md) *(and [`docs/design_system.md`](./docs/design_system.md))* |
| Finding the right module, checking namespaces, or respecting module dependency boundaries | [`docs/MODULES.md`](./docs/MODULES.md) |
| Setup, Gradle/Make build & test commands, CI checks, updating `anytype-heart` middleware, or adding a new feature module | [`docs/DEVELOPMENT.md`](./docs/DEVELOPMENT.md) *(and [`docs/Setup_For_Middleware.md`](./docs/Setup_For_Middleware.md))* |
| Avoiding known bugs, deprecated APIs (`BaseUseCase`/`Either`), reversed dependencies, dead code, or stale docs | [`docs/TECH_DEBT.md`](./docs/TECH_DEBT.md) |

## Core Reminders

- **Verify against source** when docs and code disagree, and update the affected doc in `docs/` when making architectural or structural changes.
- **Follow existing patterns** for new work:
  - Pure Compose + ViewModel + `ViewModelProvider.Factory` in `feature-*` modules (no Fragments or Dagger components inside feature modules; wire them in `app/`).
  - `ResultInteractor` / `FlowInteractor` + `AppCoroutineDispatchers` in `domain/` (avoid deprecated `BaseUseCase` / `Either`).
  - `StateFlow` for state and `Channel` for single-consumer one-shot navigation/commands (avoid legacy `LiveData`).
  - Respect the responsive `600dp` content column and bottom sheet rules in [`docs/DESIGN.md`](./docs/DESIGN.md) (never use `displayMetrics.widthPixels`, `LocalConfiguration.current.screenWidthDp`, or `fillMaxWidth()`/`fillMaxSize()` on `ModalBottomSheet`).
- **Keep changes verified**: run `make test_debug_all` (and `make compile_android_test_sources` / `./gradlew lintDebug` as appropriate). See [`CLAUDE.md`](./CLAUDE.md) for additional project guidelines.
