# UI & Presentation Design

This document describes how UI, design tokens, responsive layout, ViewModels, state management, and Compose-first feature modules are designed in `anytype-kotlin`.

> For the quick style/Figma reference, see the existing [design_system.md](./design_system.md) and [screens.md](./screens.md). For module-level architecture, see [ARCHITECTURE.md](./ARCHITECTURE.md).

---

## 1. Hybrid UI Strategy (Views + Jetpack Compose)

The codebase is mid-migration from XML Views / `RecyclerView` to Jetpack Compose:

| Layer | Technology | Notes |
|---|---|---|
| **New feature modules** (`feature-*`, `payments`, `gallery-experience`) | **100% Compose** (`compose=true`, no `viewBinding`) | Contain `@Composable` screens and ViewModels only; zero Fragments. |
| **App host shell** (`app/`) | **XML `NavHostFragment` + Fragment hosts** | 81 Fragments live in `app/`. Compose features render inside thin Fragment wrappers using `androidx.fragment.compose.content` (or `BaseComposeFragment`). |
| **Legacy / high-complexity core UI** (`core-ui/`) | **Hybrid** (155 files use `RecyclerView`/`ViewHolder`, 209 XML layouts, 105 `@Composable` files) | Block editor (`BlockAdapter`, `BlockViewHolder`, drag-and-drop) and DataView grid (`ViewerGridAdapter`) remain View/RecyclerView-based. |
| **App-level overlays** (`MainActivity`) | **ComposeView overlay** (`@+id/composeOverlay`) | Used for `SpacesIntroductionScreen` and `SharingModalHost` / `SharingModalSheet`. |

---

## 2. Design System & `core-ui` Structure

`core-ui` contains 794 main Kotlin/Java files, broken down as follows:
- **391 files (49%)**: Individual Compose `ImageVector` definitions (`Ci*.kt`) under `core_ui/widgets/objectIcon/custom_icons/`.
- **183 files**: Feature-coupled reusable UI under `core_ui/features/` (`editor/` 103, `dataview/` 29, `fields/` 11, `relations/` 7, `multiplayer/` 7, `sharing/` 5, `sets/` 5, `table/` 4, `profile/` 3, `objects/` 3, `history/` 2, plus 1 each for `wallpaper`, `search`, `navigation`, `cover`).
- **100 files**: Reusable widgets under `core_ui/widgets/` (`dv/` 25, `toolbar/` 23, `text/` 13, `objectIcon/` 8, plus root widgets like `ObjectIconCompose`, `GalleryCoverWidget`, `SpaceBackground`).
- **Design system primitives**:
  - XML text and button styles: `core-ui/src/main/res/values/design_system.xml` (plus `colors.xml`, `dimens.xml`, `styles.xml`, `attrs.xml`).
  - Compose & XML button components: [`DesignSystemButtons.kt`](../core-ui/src/main/java/com/anytypeio/anytype/core_ui/views/DesignSystemButtons.kt) (plus `DesignSystemButtons2.kt`, `DesignSystemDialogs.kt`).
  - Compose typography: [`TypographyCompose.kt`](../core-ui/src/main/java/com/anytypeio/anytype/core_ui/views/TypographyCompose.kt), `OnBoardingTypographyCompose.kt`, `OnBoardingColors.kt`.
  - Shared foundation widgets: `core_ui/foundation/` (`Foundation.kt`, `Modifiers.kt`, `SearchBar.kt`, `EmptyStates.kt`, `Warnings.kt`, `components/BottomNavigationMenu.kt`).

### Why `core-ui` depends on `presentation`
230 files in `core-ui` directly import `com.anytypeio.anytype.presentation.*` for UI models, state classes, and callbacks (dominated by `presentation.editor` with 304 imports and `presentation.sets` with 107 imports). Avoid adding new reverse dependencies from `core-ui` into `presentation` when building standalone Compose components.

### `sample/` Showcase App
`sample/` is a standalone Android application (`com.anytypeio.anytype.sample`) for previewing UI building blocks without booting Go middleware:
- `ComposeIconsActivity` (launcher) & `XmlIconsActivity` — icon catalogs.
- `DesignSystemActivity` — XML and Compose button, typography, and dialog previews (referenced by [design_system.md](./design_system.md)).
- `StyleActivity`, `StyleToolbarActivity`, `SpanActivity`, `LatexActivity`, `ComposeModalsActivity` — editor styling/rendering sandboxes.

---

## 3. ViewModel & State Management Patterns

### Reactive Streams in `presentation/`
Counts across `presentation/src/main/java`:
- **`StateFlow` / `MutableStateFlow`** (539 refs) — standard for screen/UI state.
- **`SharedFlow` / `MutableSharedFlow`** (160 refs) — transient events and multi-collector broadcasts (e.g., `BaseViewModel.toasts`).
- **`Channel`** (14 refs) — preferred in **newer** code for single-consumer one-shot navigation and commands so events like cold-start deep links are never dropped.
- **`LiveData`** (16 refs) — **legacy only**, confined to `SupportCommand`, `SupportNavigation`, `EditorViewModel`, `ObjectSetViewModel`, and `ObjectSearchViewModel`.

### Base Classes & Contracts

| Class / Interface | Location | Mechanism | Status |
|---|---|---|---|
| `NavigationViewModel<Navigation>` | [`SupportNavigation.kt`](../presentation/src/main/java/com/anytypeio/anytype/presentation/navigation/SupportNavigation.kt) | `Channel<Navigation>(Channel.UNLIMITED)` via `receiveAsFlow()` | **Recommended** for new VMs with navigation |
| `BaseViewModel` | [`BaseViewModel.kt`](../presentation/src/main/java/com/anytypeio/anytype/presentation/common/BaseViewModel.kt) | `toasts: Flow<String>` (`MutableSharedFlow(replay = 0)`) | Common base |
| `BaseListViewModel<VIEW>` | `presentation/.../common/BaseListViewModel.kt` | Adds `views: StateFlow<List<VIEW>>` | List VMs |
| `StateReducer<STATE, EVENT>` | [`StateReducer.kt`](../presentation/src/main/java/com/anytypeio/anytype/presentation/common/StateReducer.kt) | Reducer contract | Used by editor / sets |
| `SupportNavigation<Navigation>` | [`SupportNavigation.kt`](../presentation/src/main/java/com/anytypeio/anytype/presentation/navigation/SupportNavigation.kt) | `MutableLiveData<Navigation>` | Legacy |
| `SupportCommand<Command>` | [`SupportCommand.kt`](../presentation/src/main/java/com/anytypeio/anytype/presentation/common/SupportCommand.kt) | `MutableLiveData<EventWrapper<Command>>` | Legacy |
| `ViewStateViewModel<VS>` | [`ViewStateViewModel.kt`](../core-utils/src/main/java/com/anytypeio/anytype/core_utils/ui/ViewStateViewModel.kt) | `MutableLiveData<VS>` | Legacy |

### Key Complex Subsystems
- **Block-based Editor** (`presentation/editor/`, 82 files):
  - [`EditorViewModel.kt`](../presentation/src/main/java/com/anytypeio/anytype/presentation/editor/EditorViewModel.kt) (**10,173 lines**): mixes legacy `LiveData` with `StateFlow`/`SharedFlow`/`Channel`.
  - Contains an MVI-style sub-architecture under `presentation/editor/editor/` (`Store` wrapping `MutableStateFlow`, `Orchestrator`, `Interactor`, `Intent`, `Command`, `SideEffect`, `Transformation`, `ViewState`, `Proxy`) plus [`ControlPanelMachine.kt`](../presentation/src/main/java/com/anytypeio/anytype/presentation/editor/ControlPanelMachine.kt) and `DocumentExternalEventReducer`.
- **Data Views / Sets / Kanban / Gallery** (`presentation/sets/`, 54 files):
  - [`ObjectSetViewModel.kt`](../presentation/src/main/java/com/anytypeio/anytype/presentation/sets/ObjectSetViewModel.kt) (**5,213 lines**): delegates state transitions to `ObjectStateReducer` / [`DefaultObjectStateReducer.kt`](../presentation/src/main/java/com/anytypeio/anytype/presentation/sets/state/DefaultObjectStateReducer.kt) (`MutableStateFlow<ObjectState>` + `SharedFlow<List<StateSideEffect>>`).
  - Dedicated mappers for board/kanban (`BoardViewMapper`, `BoardCardMove`, `BoardColumnQuery`), gallery (`GalleryViewMapper`), and list (`ListViewMapper`) views.
- **Home Screen** (`presentation/home/`):
  - [`HomeScreenViewModel.kt`](../presentation/src/main/java/com/anytypeio/anytype/presentation/home/HomeScreenViewModel.kt) (**4,748 lines**): large, but follows the newer `NavigationViewModel` + `Channel(UNLIMITED)` + `StateFlow` pattern.
- **Feature-module ViewModels**: Plain `ViewModel` (occasionally `BaseViewModel`) exposing immutable `StateFlow<UiState>` plus `SharedFlow` or `Channel` for one-shot events, accompanied by a dedicated `ViewModelProvider.Factory`.

---

## 4. Responsive Content Column & Wallpaper Backdrop

Windows wider than `600dp` render a single centered column rather than stretched rows (`@dimen/max_content_width`: `10000dp` default in `core-utils/src/main/res/values/dimens.xml`, `600dp` in `core-utils/src/main/res/values-w600dp/dimens.xml`).

### Rules & Exact Locations
- **Per-fragment width cap** ([`ContentColumnWidth.kt`](../app/src/main/java/com/anytypeio/anytype/ui/main/ContentColumnWidth.kt)): Applied in `MainActivity`'s `FragmentLifecycleCallbacks.onFragmentViewCreated()`—**not** on the shared `FragmentContainerView`, so outgoing and incoming screens never resize during transitions.
  - Full-width exceptions (`NO_MAX_WIDTH`): `objectSetScreen`, `objectTypeScreen`, and `pageScreen` (editor).
  - All other screens cap at `@dimen/max_content_width` centered horizontally.
- **Wallpaper backdrop** ([`ContentColumnWidth.kt`](../app/src/main/java/com/anytypeio/anytype/ui/main/ContentColumnWidth.kt)):
  - `showsWallpaper()` returns `true` only for `homeScreen`, `homeScreenWidgets`, and `chatScreen`.
  - Every other destination (including `vaultScreen`) gets opaque `@color/background_primary`.
  - Wallpaper is applied on `onFragmentViewCreated`; switching back to the plain backdrop waits until `onFragmentViewDestroyed` to avoid flashing during exit animations.
- **Sizing helpers** ([`ContentWidthExtension.kt`](../core-ui/src/main/java/com/anytypeio/anytype/core_ui/extensions/ContentWidthExtension.kt) — *note: not `core-utils` as cited in `CLAUDE.md`*):
  - Never size from `displayMetrics.widthPixels` or `LocalConfiguration.current.screenWidthDp`.
  - Use `View.contentWidth()`, `contentWidthDp()`, and `Modifier.halfRowWidth()`.
- **Bottom sheets**:
  - Call `BottomSheetDialogFragment.applyContentWidthCap()` ([`BottomSheetContentWidth.kt`](../core-utils/src/main/java/com/anytypeio/anytype/core_utils/ext/BottomSheetContentWidth.kt)); already wired in `BaseBottomSheetFragment` and `BaseBottomSheetComposeFragment`.
  - On `ModalBottomSheet`, pass `sheetMaxWidth = contentWidthDp()` and `modifier = Modifier.fillMaxHeight()` — **never** `fillMaxWidth()` or `fillMaxSize()`, which override Material3's width cap.
  - Support short landscape windows (~`411dp` tall) with `verticalScroll` and `ColumnScope.SheetBottomReserve(height)` from [`ViewersWidget.kt`](../core-ui/src/main/java/com/anytypeio/anytype/core_ui/widgets/dv/ViewersWidget.kt).

---

## 5. Compose-First Feature Module Pattern

Every modern feature module (`feature-*`, `payments`, `gallery-experience`) follows this split:

```text
feature-<name>/
  src/main/java/.../
    models/            # UI models / immutable state
    presentation/      # ViewModel + ViewModelProvider.Factory (or viewmodel/)
    ui/                # @Composable screens, sheets, widgets

app/
  src/main/java/com/anytypeio/anytype/
    di/feature/...     # Dagger @Component + *Dependencies interface
    ui/...             # Thin Fragment wrapper hosting Compose content & nav
```

This keeps feature modules free of Dagger codegen and AndroidX Fragment boilerplate, and makes Compose UI and ViewModel logic easy to test in isolation.
