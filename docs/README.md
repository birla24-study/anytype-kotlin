# Documentation

Index of architecture, design, development, and contributor documentation for `anytype-kotlin`.

## Architecture & Engineering Docs

| Document | Description |
|---|---|
| [ARCHITECTURE.md](./ARCHITECTURE.md) | System architecture, module graph, startup sequence, Dagger 2 DI, navigation, Go middleware & event fan-out pipeline, storage split, and system integrations. |
| [DESIGN.md](./DESIGN.md) | Hybrid Compose/Views strategy, `core-ui` design system, ViewModel & state patterns (`StateFlow`, `Channel`, legacy `LiveData`, editor/sets reducers), responsive 600dp content column & wallpaper rules, and Compose-first feature pattern. |
| [MODULES.md](./MODULES.md) | Catalog of all 36 Gradle modules (types, namespaces, file counts, internal dependencies, and responsibilities). |
| [DEVELOPMENT.md](./DEVELOPMENT.md) | Prerequisites, build/test/CI commands, middleware update workflow, adding a new Compose-first feature module, and repo conventions. |
| [TECH_DEBT.md](./TECH_DEBT.md) | Confirmed bugs/hazards, large monolithic files, coexisting legacy vs modern patterns, reversed/stale dependencies, and stale docs. |

## Existing Guides & References

| Document | Description |
|---|---|
| [design_system.md](./design_system.md) | Quick reference for Figma links, XML/Compose typography & button styles, and the `sample` app. |
| [screens.md](./screens.md) | Brief screen hierarchy notes (Set/Collection relation modals and `sample` app screens). |
| [Setup_For_Middleware.md](./Setup_For_Middleware.md) | Setting up Go/NDK to build and publish a custom `anytype-heart` Android library locally. |
| [quick-capture-android-spec.md](./quick-capture-android-spec.md) | Specification for Quick Capture on Android. |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | Contribution guidelines. |
| [SECURITY.md](./SECURITY.md) | Security reporting guidelines. |
| [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md) | Community code of conduct. |
| [`plans/`](./plans) · [`superpowers/`](./superpowers) | Historical feature plans and design specs. |
