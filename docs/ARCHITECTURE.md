# Architecture

Anytype for Android (`anytype-kotlin`) is a **36-module** local-first Android client whose domain engine runs in the Go **`anytype-heart`** library (`io.anyproto:anytype-heart-android:v0.51.15`) over JNI and Protocol Buffers (Square Wire `5.3.5`).

> Related docs: [DESIGN.md](./DESIGN.md) · [MODULES.md](./MODULES.md) · [DEVELOPMENT.md](./DEVELOPMENT.md) · [TECH_DEBT.md](./TECH_DEBT.md) · [docs/README.md](./README.md)

---

## 1. Architectural Style & Layering

The project combines a **Clean Architecture core** (`core-models` ← `domain` ← `data` ← `middleware`/`persistence`/`device`/`clipboard`) with **Compose-first vertical feature modules** (`feature-*`, `payments`, `gallery-experience`). The `app` module is the **composition root**: it owns Dagger 2 wiring, all 81 Fragments, app-level XML navigation, and Android system integrations.

```mermaid
flowchart TD
    app["app<br/>(Shell, Dagger Root, 81 Fragments, Nav XML)"]
    features["11 feature-* + payments + gallery-experience<br/>(Compose UI + ViewModels, 0 Fragments, 0 DI)"]
    coreui["core-ui<br/>(Design System, Compose & XML Widgets,<br/>Editor & DataView RecyclerView UI)"]
    pres["presentation<br/>(109 ViewModels, Editor, Sets, Relations)"]
    domain["domain (pure JVM)<br/>(Interactors, Use Cases, Repo Interfaces, Stores)"]
    data["data (pure JVM)<br/>(Repo Impls & Remote/Cache Contracts)"]
    mw["middleware<br/>(Go anytype-heart JNI + Event Pump)"]
    proto["protocol<br/>(14.1k lines .proto via Square Wire)"]
    pers["persistence<br/>(Room, Proto DataStore, EncryptedPrefs)"]
    dev["device / clipboard / core-ai"]
    core["core-models (pure JVM) | core-utils<br/>localization | analytics | crash-reporting | library-*"]

    app --> features
    app --> coreui
    app --> pres
    app --> mw
    app --> pers
    app --> dev
    features --> coreui
    features --> pres
    features --> domain
    coreui --> pres
    pres --> domain
    data --> domain
    mw --> data
    mw --> proto
    pers --> data
    pers --> dev
    dev --> data
    domain --> core
```

### Runtime Request & Event Flow

```mermaid
sequenceDiagram
    participant UI as Fragment / Compose Screen
    participant VM as ViewModel (presentation / feature-*)
    participant UC as Interactor / UseCase (domain)
    participant Repo as Repository (data)
    participant MW as BlockMiddleware / AuthMiddleware
    participant Go as anytype-heart (Go via JNI)
    participant Pump as EventHandler + EventHandlerChannel
    participant Store as Domain Channel / Store

    UI->>VM: User action / intent
    VM->>UC: run() / execute() / stream()
    UC->>Repo: Repository method
    Repo->>MW: BlockRemote / AuthRemote
    MW->>Go: Wire-encoded RPC bytes (blocking JNI)
    Go-->>MW: Wire-encoded Response bytes
    MW-->>Repo: Mapped core-models entity
    Repo-->>UC: Domain result
    UC-->>VM: Resultat / Flow / Either
    VM-->>UI: StateFlow / Channel / LiveData

    Go--)Pump: onRawEvent(bytes) [Go thread]
    Pump->>Pump: Single coroutine decodes Event proto
    Pump-->>Store: Fan-out by EventGroup bitmask
    Store-->>VM: SharedFlow / StateFlow update
```

Key architectural invariants:
- **`domain` and `data` are pure JVM Kotlin libraries** with zero Android dependencies.
- **`data` does not depend on `middleware`, `persistence`, `device`, or `clipboard`**. It defines contracts (`BlockRemote`, `AuthRemote`, `AuthCache`, `UserSettingsCache`, `Device`, `ClipboardDataStore.*`, etc.) that outer modules implement and `app/di/` wires together.
- **Feature modules own no Dagger components and no Fragments**. `app/` creates their Dagger components under `app/src/main/java/com/anytypeio/anytype/di/feature/` and hosts thin Fragment wrappers.
- **Notable exception**: `core-ui` depends on `presentation` directly (230 files import `presentation.*` UI state/models/callbacks). See [TECH_DEBT.md](./TECH_DEBT.md).

---

## 2. Application Startup (`app/`)

Entry point: [`AndroidApplication.kt`](../app/src/main/java/com/anytypeio/anytype/app/AndroidApplication.kt) (`Application`, `HasComponentDependencies`, `SingletonImageLoader.Factory`).

`onCreate()` sequence:
1. Optional `enableStrictMode()` (gated by `BuildConfig.ENABLE_STRICT_MODE`, currently `false`).
2. `Timber.DebugTree()` in debug builds only.
3. Load native `libsignal_handler` (`app/src/main/cpp/signal_handler.c`) to catch and ignore `SIGSYS` signals.
4. Build lazy `DaggerMainComponent` with `ContextModule(this)` and inject app singletons (`AmplitudeTracker`, `LocalNetworkAddressHandler`, `DiscoveryManager`, `CrashReporter`, `AppStateService`, `ComponentDependenciesProvider`).
5. Register `AppStateService` on `ProcessLifecycleOwner` to forward foreground/background state to middleware.
6. Initialize Amplitude (5-minute session timeout, IP address disabled) and Sentry crash reporting (manifest `io.sentry.dsn`).
7. Start `LocalNetworkAddressHandler` and mDNS `DiscoveryManager` (defensively wrapped in `try/catch` for Go/JNI edge cases).
8. Create `anytype_notification_channel` (`IMPORTANCE_HIGH`).

Coil 3 `ImageLoader` is configured with `VideoFrameDecoder`, `OkHttpNetworkFetcherFactory` + `CacheControlCacheStrategy`, `SvgDecoder`, and `AnimatedImageDecoder` (API 28+) / `GifDecoder`.

---

## 3. Dependency Injection (Dagger 2)

- **Root component**: [`MainComponent.kt`](../app/src/main/java/com/anytypeio/anytype/di/main/MainComponent.kt) (`@Singleton`, 21 Dagger modules).
- **Scopes** (`core-utils/src/main/java/com/anytypeio/anytype/core_utils/di/scope/`): `@PerScreen`, `@PerFeature`, `@PerModal`, `@PerDialog`, plus a few feature-local `@Scope` annotations.
- **Lifecycle manager**: [`ComponentManager.kt`](../app/src/main/java/com/anytypeio/anytype/di/common/ComponentManager.kt) (~1,384 lines, 129 component holders) caches and releases feature components via wrapper types (`Component`, `ComponentWithParams`, `ComponentMap`, `ComponentMapWithParam`, `DependentComponentMap`). Callers invoke `.get()` on entry and `.release()` on teardown.

Two feature DI patterns coexist:
1. **Component Dependencies (newer, dominant — 62 bindings)**: `MainComponent` extends 62 `*Dependencies` interfaces (all extending [`ComponentDependencies`](../app/src/main/java/com/anytypeio/anytype/di/common/ComponentDependencies.kt)) and binds itself into a `Map<Class<out ComponentDependencies>, ComponentDependencies>` via `@ComponentDependenciesKey` + `@IntoMap`. Feature components declare `dependencies = [FeatureDependencies::class]`.
   > ProGuard note: `app/proguard-rules.pro` keeps interfaces extending `ComponentDependencies` so R8 does not merge map keys.
2. **Subcomponents (older/nested — 10 root subcomponents)**: `MainComponent` exposes builders/factories for `EditorSubComponent`, `ObjectSetSubComponent`, `MainEntrySubComponent`, `CreateBookmarkSubComponent`, `ObjectTypeChangeSubComponent`, `CreateObjectSubComponent`, `ProfileSubComponent`, `DebugSettingsSubComponent`, `KeychainPhraseSubComponent`, and `LogoutWarningSubComponent`. `EditorSubComponent` and `ObjectSetSubComponent` spawn additional child subcomponents.

**ViewModel injection**: There is **no** `@AssistedInject` and **no** `@IntoMap` ViewModel multibinding. Each feature component provides its own `ViewModelProvider.Factory`, receiving runtime arguments via `@BindsInstance`.

---

## 4. Navigation & Shell (`app/`)

- **Single-activity shell**: [`MainActivity.kt`](../app/src/main/java/com/anytypeio/anytype/ui/main/MainActivity.kt) (`singleTask`, edge-to-edge, `adjustResize`) hosts:
  - `NavHostFragment` (`@+id/fragment`) loading `app/src/main/res/navigation/graph.xml` (5 nested graphs + included `nav_editor_modal.xml`, `nav_templates_modal.xml`, `nav_quick_capture.xml`, `nav_relations.xml`).
  - `ComposeView` (`@+id/composeOverlay`) for app-level Compose overlays (`SpacesIntroductionScreen`, `SharingModalHost`).
- **SafeArgs**: Plugin is enabled, though only `CreateSpaceFragment` uses generated `navArgs`; most screens pass manual `Bundle` / `.args(...)` helpers and `R.id.*`.
- **Imperative bridge**: [`Navigator.kt`](../app/src/main/java/com/anytypeio/anytype/navigation/Navigator.kt) implements [`AppNavigation`](../presentation/src/main/java/com/anytypeio/anytype/presentation/navigation/AppNavigation.kt) (bound/unbound in `onResume`/`onPause`). [`DefaultNavigationBackStackInspector.kt`](../app/src/main/java/com/anytypeio/anytype/navigation/DefaultNavigationBackStackInspector.kt) inspects object entries in `NavController.currentBackStack`.
- **Nested Compose `NavHost`**: Used inside individual feature host Fragments (`OnboardingFragment`, `DateObjectFragment`, `AllContentFragment`, `VersionHistoryFragment`, `MembershipFragment`, `ObjectTypeFragment`, `GalleryInstallationFragment`).
- **Deep links & sharing**: [`Deeplinks.kt`](../app/src/main/java/com/anytypeio/anytype/other/Deeplinks.kt) (`DefaultDeepLinkResolver`) handles `anytype://` and `https://*.any.coop` links (`invite`, `hi`, `object`, `membership`, `os-widget`, experience imports, download links) without `<deepLink>` XML tags. `ACTION_SEND` / `ACTION_SEND_MULTIPLE` route through `MainViewModel.onShareIntent()` to `SharingModalHost`.
- **Content column & wallpaper**: Managed by [`ContentColumnWidth.kt`](../app/src/main/java/com/anytypeio/anytype/ui/main/ContentColumnWidth.kt). See [DESIGN.md](./DESIGN.md#4-responsive-content-column--wallpaper-backdrop) for full rules.

---

## 5. Middleware, Protobuf & Event Streaming

### Protobuf (`protocol/`)
All 7 `.proto` files (14,110 lines) compile via Square Wire `5.3.5` with Kotlin codegen and **no gRPC `service` blocks**:
- `commands.proto` (10,178 lines): Single `Rpc` namespace with **45 topic groups** (`Space`, `Account`, `Object`, `ObjectType`, `Relation`, `Block*`, `Chat`, `Membership*`, `AI`, `Gallery`, etc.), each structured `Topic > Action > (Request, Response)`.
- `events.proto` (1,639 lines): `Event` wrapping `repeated Event.Message` with a `oneof value`.
- `models.proto` (1,901 lines), `changes.proto` (274), `localstore.proto` (72), `export_report.proto` (39), `clipboard.proto` (7).

### RPC Layer (`middleware/`)
- [`MiddlewareServiceImplementation.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/service/MiddlewareServiceImplementation.kt) (3,146 lines): Encodes request proto → calls blocking `service.Service.*(bytes)` → decodes response proto → checks `error != null && error.code != NULL`.
- [`Middleware.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/interactor/Middleware.kt) (3,599 lines): Facade over `MiddlewareService`, mappers ([`ToCoreModelMappers.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/mappers/ToCoreModelMappers.kt), [`ToMiddlewareModelMappers.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/mappers/ToMiddlewareModelMappers.kt)), and `MiddlewareProtobufLogger`.
- [`BlockMiddleware.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/block/BlockMiddleware.kt) (1,309 lines) and [`AuthMiddleware.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/auth/AuthMiddleware.kt) implement `data`'s `BlockRemote` and `AuthRemote`.
- **Threading**: `Middleware` calls are **synchronous and blocking**. Debug builds check [`ThreadInfo.kt`](../core-utils/src/main/java/com/anytypeio/anytype/core_utils/tools/ThreadInfo.kt) and emit a `Timber.w` warning when called on the main thread. Callers are responsible for hopping to `Dispatchers.IO`.
- **Error mapping**: Most RPCs throw untyped `Exception(error.description)`. Typed exceptions exist for select flows such as [`AccountSelectError.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/service/AccountSelectError.kt), `CreateAccountException`, `MigrationFailedException.NotEnoughSpace`, `NotFoundObjectException`, `AnytypeNeedsUpgradeException`, `UndoRedoExhaustedException`, `MultiplayerError`, `SpaceInviteError`, and `MembershipErrors`.

### Event Fan-Out Pipeline
```mermaid
flowchart LR
    Go["Go anytype-heart<br/>Service.setEventHandlerMobile"]
    Reg["DefaultMiddlewareEventRegistrar"]
    EH["EventHandler<br/>UNLIMITED ByteArray Channel"]
    Pump["Single Consumer Coroutine<br/>(decode + catch non-cancel)"]
    Mux["EventHandlerChannelImpl<br/>per-collector UNLIMITED Channel"]
    G["9 EventGroup bitmask streams"]

    Go --> Reg --> EH --> Pump --> Mux --> G
```

- [`MiddlewareEventRegistrar.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/interactor/MiddlewareEventRegistrar.kt) registers the callback on `Service.setEventHandlerMobile`.
- [`EventHandler.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/interactor/EventHandler.kt) enqueues raw `ByteArray` payloads without blocking or throwing on the Go thread, then decodes serially in a single coroutine. Non-cancellation exceptions are caught and logged so a malformed event cannot kill the pump. Backlog warnings log every 5,000 queued items.
- [`EventHandlerChannel.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/interactor/EventHandlerChannel.kt) demuxes decoded events into per-subscriber `UNLIMITED` channels inside `CopyOnWriteArraySet<Subscriber>` keyed by [`EventGroup.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/EventGroup.kt) bitmasks (`EDITOR`, `SUBSCRIPTION`, `CHAT`, `SYNC_P2P`, `PROCESS`, `ACCOUNT`, `FILE`, `MEMBERSHIP`, `NOTIFICATIONS`). Slow consumers only buffer their own queue.
- `EventGroup` intentionally **fails open** (e.g., `objectDetails*` routes to `EDITOR | SUBSCRIPTION`).
- [`MiddlewareSubscriptionEventChannel.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/interactor/MiddlewareSubscriptionEventChannel.kt) parses once with `shareIn(scope, SharingStarted.Eagerly, replay = 0)` and uses `bufferWithSynchronousSubscription()` (`CoroutineStart.UNDISPATCHED`) to close the race between sending a subscribe RPC and attaching its collector.

---

## 6. Domain, Data & Storage Split

### `domain/` (pure JVM, 433 files)
- **Interactor/UseCase base classes**:
  - Current: `ResultInteractor<P, R>` (**192 subclasses**), `FlowInteractor<P, R>` (7), `Interactor<P>` (2) in [`Interactor.kt`](../domain/src/main/java/com/anytypeio/anytype/domain/base/Interactor.kt), backed by [`Resultat.kt`](../domain/src/main/java/com/anytypeio/anytype/domain/base/Resultat.kt) (`Loading` / `Success` / `Failure`).
  - Deprecated (still present): `BaseUseCase<Type, Params>` (**95 subclasses**) in [`BaseUseCase.kt`](../domain/src/main/java/com/anytypeio/anytype/domain/base/BaseUseCase.kt) returning `Either<Throwable, Type>`, plus `FlowUseCase` (5) and `ResultatInteractor` (2).
- **Repositories (6 interfaces)**: [`BlockRepository.kt`](../domain/src/main/java/com/anytypeio/anytype/domain/block/repo/BlockRepository.kt) (619-line god-interface), [`AuthRepository.kt`](../domain/src/main/java/com/anytypeio/anytype/domain/auth/repo/AuthRepository.kt), [`UserSettingsRepository.kt`](../domain/src/main/java/com/anytypeio/anytype/domain/config/UserSettingsRepository.kt), `InfrastructureRepository`, `PersonalFavoritesRepository`, `UnsplashRepository`.
- **In-memory reactive stores** (`domain/objects/`): [`ObjectStore.kt`](../domain/src/main/java/com/anytypeio/anytype/domain/objects/ObjectStore.kt), [`StoreOfRelations.kt`](../domain/src/main/java/com/anytypeio/anytype/domain/objects/StoreOfRelations.kt) (`Mutex` + `MutableSharedFlow<TrackedEvent>`), `StoreOfObjectTypes`, `StoreOfRelationOptions`, `CrossSpaceSubscriptionContainer`, `StorelessSubscriptionContainer`, `ChatContainer`.
- **Dispatchers**: [`AppCoroutineDispatchers.kt`](../domain/src/main/java/com/anytypeio/anytype/domain/base/AppCoroutineDispatchers.kt) (`io`, `computation`, `main`).

### `data/` (pure JVM, 47 files)
Primarily thin pass-throughs under the legacy package prefix `com.anytypeio.anytype.data.auth.*`:
- [`BlockDataRepository.kt`](../data/src/main/java/com/anytypeio/anytype/data/auth/repo/block/BlockDataRepository.kt) (1,330 lines) delegates to `BlockRemote` (catches `AnytypeNeedsUpgradeException`, `NotFoundObjectException`, `UndoRedoExhaustedException` on select methods).
- [`AuthDataRepository.kt`](../data/src/main/java/com/anytypeio/anytype/data/auth/repo/AuthDataRepository.kt) coordinates `AuthCacheDataStore` and `AuthRemoteDataStore` via `AuthDataStoreFactory`.
- [`UserSettingsDataRepository.kt`](../data/src/main/java/com/anytypeio/anytype/data/auth/repo/UserSettingsDataRepository.kt), [`PersonalFavoritesDataRepository.kt`](../data/src/main/java/com/anytypeio/anytype/data/auth/repo/favorites/PersonalFavoritesDataRepository.kt), [`ClipboardDataRepository.kt`](../data/src/main/java/com/anytypeio/anytype/data/auth/repo/clipboard/ClipboardDataRepository.kt), `UnsplashDataRepository`, `InfrastructureDataRepository`.

### Storage Split: Go Middleware vs Android (`persistence/`)

| Storage Mechanism | Source | Data Stored |
|---|---|---|
| **Go middleware (`anytype-heart`)** | Local disk path from `PathProvider` | **All user content & domain state**: objects, blocks, spaces, types, relations, options, chats, memberships, files, sync state, search indexes, version history. |
| **Room (`AnytypeDatabase`)** | [`AnytypeDatabase.kt`](../persistence/src/main/java/com/anytypeio/anytype/persistence/db/AnytypeDatabase.kt) (`v1`, `exportSchema = false`, no migrations) | Single table `Accounts` (`AccountTable`: `id`, `timestamp`, deprecated `color`/`name`). |
| **Proto DataStore (Wire)** | [`preferences.proto`](../persistence/src/main/proto/preferences.proto), [`Preferences.kt`](../persistence/src/main/java/com/anytypeio/anytype/persistence/preferences/Preferences.kt) | `space-preferences.pb` (pinned types, last opened object, search history, wallpaper, widget layout/expansion, cached vault sort keys) and `vault-preferences.pb` (date formats, recent chat reactions, onboarding flags, app versions). Includes [`WallpaperMigration.kt`](../persistence/src/main/java/com/anytypeio/anytype/persistence/preferences/WallpaperMigration.kt). |
| **EncryptedSharedPreferences** | [`KeystoreManager.kt`](../app/src/main/java/com/anytypeio/anytype/security/KeystoreManager.kt), [`DefaultAuthCache.kt`](../persistence/src/main/java/com/anytypeio/anytype/persistence/repo/DefaultAuthCache.kt) | `mnemonic` and `current_account` (AES256-SIV keys / AES256-GCM values; lazy read-time migration from plain prefs). |
| **Plain `SharedPreferences`** | [`DefaultUserSettingsCache.kt`](../persistence/src/main/java/com/anytypeio/anytype/persistence/repo/DefaultUserSettingsCache.kt), [`DefaultDebugSettingsCache.kt`](../persistence/src/main/java/com/anytypeio/anytype/persistence/repo/DefaultDebugSettingsCache.kt), [`NetworkModeProvider.kt`](../persistence/src/main/java/com/anytypeio/anytype/persistence/networkmode/NetworkModeProvider.kt) | `current_space`, `theme_mode`, `default_object_types`, download/quick-capture toggles, debug flags, and network mode config (`DEFAULT`/`LOCAL`/`CUSTOM`). |

*(Separately, `feature-os-widgets` maintains its own `preferencesDataStore` in `OsWidgetsDataStore.kt`.)*

---

## 7. System & Background Integrations

- **Push Notifications**: [`AnytypePushService.kt`](../app/src/main/java/com/anytypeio/anytype/device/AnytypePushService.kt) (`FirebaseMessagingService`) checks `AuthStatus` and delegates to [`PushMessageProcessor.kt`](../app/src/main/java/com/anytypeio/anytype/device/PushMessageProcessor.kt), which clears notifications on `x-any-type="silent"` or decrypts/verifies payloads via `DecryptionPushContentService` for `"normal"` pushes when backgrounded.
- **Local Notifications**: `AnytypeNotificationService` handles multiplayer join/leave/approval/permission notifications targeting `MainActivity`.
- **Network & App Lifecycle (`device/`)**:
  - [`AppStateService.kt`](../device/src/main/java/com/anytypeio/anytype/device/AppStateService.kt) reports `FOREGROUND`/`BACKGROUND` transitions to middleware and stamps `lastBackgroundedAt`.
  - [`NetworkConnectionStatus.kt`](../device/src/main/java/com/anytypeio/anytype/device/network_type/NetworkConnectionStatus.kt) feeds ordered connectivity reports through an `UNLIMITED` `Channel` into blocking `setDeviceNetworkState` JNI calls; deliberately ignores `NET_CAPABILITY_VALIDATED` so LAN-only P2P sync is not throttled.
- **Peer Discovery**: [`MDNSProvider.kt`](../middleware/src/main/java/com/anytypeio/anytype/middleware/discovery/MDNSProvider.kt) bridges Android NSD/mDNS into `anytype-heart` via `Service.setDiscoveryProxy`.
- **On-device AI (`core-ai/`)**: [`MlKitTypeSuggestionEngine.kt`](../core-ai/src/main/java/com/anytypeio/anytype/core_ai/MlKitTypeSuggestionEngine.kt) wraps ML Kit GenAI Prompt API (Gemini Nano / AICore) behind `FlagGatedTypeSuggestionEngine` ([`AiModule.kt`](../app/src/main/java/com/anytypeio/anytype/di/main/AiModule.kt)) with a 2,500 ms timeout and strict output validation against known `typeNames`.
- **Home-Screen Widgets (`feature-os-widgets`)**: 5 `GlanceAppWidgetReceiver`s and 4 config activities, currently **`android:enabled="false"`** in `feature-os-widgets/src/main/AndroidManifest.xml` until production-ready.
- **App Shortcuts & Sharing**: Dynamic shortcuts via `ShortcutManagerCompat`; `FileProvider` for sharing. **WorkManager is not used** anywhere in the repository.
- **Activities**: `MainActivity`, `SettingsActivity`, `QrScannerActivity` (CameraX + ML Kit barcode), and `MediaActivity`.
