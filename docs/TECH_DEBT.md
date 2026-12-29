# Known Bugs, Tech Debt & Quirks

Concrete issues and architectural leftovers observed during the codebase audit. Track these so new changes don't copy legacy patterns or trip on silent edge cases.

> Related docs: [ARCHITECTURE.md](./ARCHITECTURE.md) · [DESIGN.md](./DESIGN.md) · [MODULES.md](./MODULES.md)

---

## 1. Confirmed Bugs / Subtle Hazards

| Area | Location | Issue |
|---|---|---|
| **Dropped restrictions** | [`ObjectWrapper.kt`](../core-models/src/main/java/com/anytypeio/anytype/core_models/ObjectWrapper.kt) (lines 97–99, 217–219, 297–299) | All three `restrictions` getters do `is Double -> buildList { ObjectRestriction.entries.firstOrNull { it.code == value.toInt() } }` without calling `add(...)`, returning an empty list whenever `RESTRICTIONS` is a single `Double`. |
| **Swallowed `CancellationException`** | `core-utils/.../ui/` (`BaseFragment`, `BaseComposeFragment`, `BaseBottomSheetFragment`, `BaseBottomSheetComposeFragment`) | `proceed()` catches `Exception` inside `onEach` and logs it instead of rethrowing `CancellationException`. |
| **Inconsistent cache write/read** | [`DefaultUserSettingsCache.kt`](../persistence/src/main/java/com/anytypeio/anytype/persistence/repo/DefaultUserSettingsCache.kt) | `setDefaultObjectType()` writes to both `SharedPreferences` and `spacePrefsStore`, while `getDefaultObjectType()` reads only from `SharedPreferences`. Also declares `Context.spacePrefsStore` / `Context.vaultPrefsStore` as instance member extension properties instead of top-level properties. |
| **Incomplete `clear()`** | [`DefaultUserSettingsCache.kt`](../persistence/src/main/java/com/anytypeio/anytype/persistence/repo/DefaultUserSettingsCache.kt) | `clear()` clears `spacePrefsStore`, `osWidgetDataCleaner`, and 5 legacy/session keys, leaving `vaultPrefsStore`, `DEFAULT_OBJECT_TYPES_KEY`, `LAST_BACKGROUNDED_AT_KEY`, and device flags intact. |
| **Unconditional debug response logging** | `MiddlewareProtobufLogger.Impl.logResponse(any, time)` | Logs even when `isLogMiddlewareInteraction` is `false` (only gated by `BuildConfig.DEBUG` at call sites). |
| **Main-thread blocking calls** | `middleware/` (`AuthMiddleware`, `Middleware`) | `Middleware` is synchronous/blocking; `AuthMiddleware` wraps only `recoverAccount()` in `withContext(Dispatchers.IO)`, leaving other `suspend` methods to rely on callers hopping off Main. |
| **Cancelled AI calls look like "unclassified"** | [`MlKitTypeSuggestionEngine.kt`](../core-ai/src/main/java/com/anytypeio/anytype/core_ai/MlKitTypeSuggestionEngine.kt) | `suggest()` wraps `generateContent` in `runCatching`, which catches `CancellationException` too (documented inline). |

---

## 2. Large Monolithic Files & God Interfaces

| File | Size | Notes |
|---|---|---|
| [`EditorViewModel.kt`](../presentation/src/main/java/com/anytypeio/anytype/presentation/editor/EditorViewModel.kt) | 10,173 lines | Mixes legacy `LiveData`, `StateFlow`, `SharedFlow`, `Channel`, and an embedded MVI sub-architecture (`presentation/editor/editor/`). |
| [`ObjectSetViewModel.kt`](../presentation/src/main/java/com/anytypeio/anytype/presentation/sets/ObjectSetViewModel.kt) | 5,213 lines | Mixes `LiveData` (`SupportNavigation`), `StateFlow`, `SharedFlow`, `Channel`, and `ObjectStateReducer`. |
| [`HomeScreenViewModel.kt`](../presentation/src/main/java/com/anytypeio/anytype/presentation/home/HomeScreenViewModel.kt) | 4,748 lines | Large, though uses the newer `NavigationViewModel` + `Channel` + `StateFlow` pattern. |
| [`Middleware.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/interactor/Middleware.kt) | 3,599 lines | Single facade for all Go RPC domains. |
| [`MiddlewareServiceImplementation.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/service/MiddlewareServiceImplementation.kt) | 3,146 lines | Mechanical Wire encode/decode JNI wrapper. |
| [`ComponentManager.kt`](../app/src/main/java/com/anytypeio/anytype/di/common/ComponentManager.kt) | ~1,384 lines | 129 manual DI component holders. |
| [`ToCoreModelMappers.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/mappers/ToCoreModelMappers.kt) | 1,360 lines | Large proto → `core-models` mapper. |
| [`BlockDataRepository.kt`](../data/src/main/java/com/anytypeio/anytype/data/auth/repo/block/BlockDataRepository.kt) | 1,330 lines | Thin pass-through mirroring `BlockRepository`. |
| [`BlockMiddleware.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/block/BlockMiddleware.kt) | 1,309 lines | Mirrors `BlockRemote`. |
| [`BlockRepository.kt`](../domain/src/main/java/com/anytypeio/anytype/domain/block/repo/BlockRepository.kt) | 619 lines | God-interface spanning blocks, objects, dataviews, search, tables, spaces, widgets, relations, invites, gallery, memberships, history, chats, publishing, and debug commands. |

---

## 3. Coexisting Legacy & Modern Patterns

- **Domain interactors**: `ResultInteractor` (192 subclasses, current) coexists with `@Deprecated BaseUseCase` (95 subclasses returning `@Deprecated Either`) and `@Deprecated Result` (5 files).
- **ID types in `core-models/`**: Three competing definitions exist—`typealias` in [`Alias.kt`](../core-models/src/main/java/com/anytypeio/anytype/core_models/Alias.kt), active `@JvmInline value class`es in [`Primitives.kt`](../core-models/src/main/java/com/anytypeio/anytype/core_models/primitives/Primitives.kt), and unused private-field `@JvmInline value class`es in `inline/{Id,Key,Ctx}.kt`.
- **Dagger feature wiring**: 62 `ComponentDependencies` bindings coexist with 10 legacy root subcomponents.
- **Navigation / VM events**: `Channel`-based `NavigationViewModel` coexists with `LiveData`-based `SupportNavigation` / `SupportCommand` / `ViewStateViewModel`.
- **UI framework**: Compose-first feature modules coexist with 155 `RecyclerView`/`ViewHolder` files and 209 XML layouts in `core-ui/`.

---

## 4. Module Boundary, Dead Code & Stale Docs

- **Reversed/unusual module dependencies**:
  - `core-ui` depends on `:presentation` (230 files import `presentation.*`).
  - `library-page-icon-picker-widget` depends on `:presentation`.
  - `feature-vault/build.gradle` declares `:feature-chats` with **zero** code references to `feature_chats` (stale dependency).
- **Dead / hardcoded code**:
  - `Middleware.blockRelationAdd` throws `TODO("relations refactoring")`.
  - `enableMembershipV2 = false` is hardcoded in `Middleware.accountCreate` and `accountSelect`.
  - `featureToggles` parameter is unused in `MiddlewareServiceImplementation`.
  - `isConciseLogging` getter is hardcoded to `false` in `MiddlewareProtobufLogger.Impl`.
  - `BaseFragment.applyWindowRootInsets` is a `private var` hardcoded to `true`.
  - `DocumentEmojiIconPickerAdapter.update()` calls `notifyDataSetChanged()` despite `ObjectIconPickerViewDiffUtil` existing in the same module.
  - `feature-os-widgets` receivers and config activities are disabled (`android:enabled="false"`) in the manifest.
- **Package / naming leftovers**:
  - All of `data/` lives under the legacy package prefix `com.anytypeio.anytype.data.auth.*` (even non-auth repositories).
  - [`PushKey.kt`](../core-models/src/main/java/com/anytypeio/anytype/presentation/notifications/PushKey.kt) lives in `core-models` under package `presentation.notifications`.
  - `library-emojifier` tests remain under legacy package `com.agileburo.anytype.emojifier`.
  - Filename typo: `domain/src/main/java/com/anytypeio/anytype/domain/event/interactor/SpaceSyncAndP2PStatusProvider {.kt`.
  - Coexisting `domain/object/` (use cases) and `domain/objects/` (stores).
- **Stale docs**:
  - [`RELATIONS_REFACTORING.md`](../RELATIONS_REFACTORING.md): old unchecked 2022 checklist whose refactoring has already landed in `middleware/`.
  - [`CLAUDE.md`](../CLAUDE.md): cites `View.contentWidth()`, `contentWidthDp()`, and `Modifier.halfRowWidth()` under `core-utils`, though they live in [`ContentWidthExtension.kt`](../core-ui/src/main/java/com/anytypeio/anytype/core_ui/extensions/ContentWidthExtension.kt) (and `contentColumnMaxWidth()` / `showsWallpaper()` live in [`ContentColumnWidth.kt`](../app/src/main/java/com/anytypeio/anytype/ui/main/ContentColumnWidth.kt)).
