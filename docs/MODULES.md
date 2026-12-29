# Module Catalog

Complete reference for all **36 Gradle modules** declared in [`settings.gradle`](../settings.gradle). Dependencies reflect `implementation`/`api` project references only (`testImplementation` test fixtures are omitted for clarity).

> Related docs: [ARCHITECTURE.md](./ARCHITECTURE.md) · [DESIGN.md](./DESIGN.md) · [DEVELOPMENT.md](./DEVELOPMENT.md)

---

## App Shells & Build Helpers

| Module | Type | Namespace | Main / Test Files | Internal Dependencies | Role |
|---|---|---|---|---|---|
| `:app` | Android App | `com.anytypeio.anytype` | 367 / 81 | All layer, infra, and feature modules | Main Android client (`io.anytype.app`), composition root, Dagger 2 components, 81 Fragments, XML navigation graphs, FCM push, deep links, share intents. |
| `:sample` | Android App | `com.anytypeio.anytype.sample` | 28 / 0 | `core-models`, `core-ui`, `core-utils`, `presentation` | Standalone design-system, icon catalog, and editor styling sandbox app (`ComposeIconsActivity`, `DesignSystemActivity`, etc.). |
| `:libs` | Maven Publish | — | 0 / 0 | — | Helper module (`maven-publish`) for publishing a local custom `libs/lib.aar` (`io.anyproto:anytype-heart-android:0.99`) to `mavenLocal()`. |

## Core Pure-JVM Layers

| Module | Type | Namespace | Main / Test Files | Internal Dependencies | Role |
|---|---|---|---|---|---|
| `:core-models` | JVM/Kotlin | — | 112 / 5 | — | Immutable domain entities (`Block`, `ObjectWrapper`, `ObjectView`, `Relation`, `Command`, `Event`, `Account`, `Primitives`, `Relations`, `ObjectTypeIds`). |
| `:domain` | JVM/Kotlin | — | 433 / 69 | `core-models` | Clean Architecture domain layer: `ResultInteractor`/`BaseUseCase`, 6 repository interfaces (incl. `BlockRepository`), 79 port interfaces, in-memory reactive stores (`ObjectStore`, `StoreOfRelations`, etc.), `AppCoroutineDispatchers`. |
| `:data` | JVM/Kotlin | — | 47 / 3 | `core-models`, `domain` | Repository implementations (`BlockDataRepository`, `AuthDataRepository`, `UserSettingsDataRepository`, `PersonalFavoritesDataRepository`, `ClipboardDataRepository`, etc.) and remote/cache contracts (`BlockRemote`, `AuthRemote`, `AuthCache`, etc.). |

## Backend, Storage & Platform Adapters

| Module | Type | Namespace | Main / Test Files | Internal Dependencies | Role |
|---|---|---|---|---|---|
| `:protocol` | Android Lib | `com.anytypeio.anytype.protocol` | 0 / 0 *(7 `.proto`)* | — | Square Wire `5.3.5` Kotlin codegen from 14,110 lines of protobuf (`commands.proto`, `events.proto`, `models.proto`, `changes.proto`, `localstore.proto`, `export_report.proto`, `clipboard.proto`). |
| `:middleware` | Android Lib | `com.anytypeio.anytype.middleware` | 53 / 15 | `core-models`, `core-utils`, `data`, `protocol` | Wraps Go `anytype-heart-android` JNI bindings (`Middleware`, `MiddlewareServiceImplementation`, `BlockMiddleware`, `AuthMiddleware`), proto mappers, mDNS discovery (`MDNSProvider`), and the `EventHandler` → `EventHandlerChannel` fan-out pump. |
| `:persistence` | Android Lib | `com.anytypeio.anytype.persistence` | 16 / 4 | `core-models`, `data`, `device`, `domain` | Room DB (`AnytypeDatabase` — `Accounts` table only), Wire Proto DataStore (`space-preferences.pb`, `vault-preferences.pb`), `DefaultAuthCache` (`EncryptedSharedPreferences`), `DefaultUserSettingsCache`, `DefaultDebugSettingsCache`, `DefaultNetworkModeProvider`. |
| `:device` | Android Lib | `com.anytypeio.anytype.device` | 10 / 3 | `core-models`, `data`, `domain`, `localization` | `AndroidDevice`, `AndroidDeviceDownloader`, `AppStateService`, `NetworkConnectionStatus`, `DeviceTokenStoringServiceImpl`, `SharedFileUploader`, date/locale providers. |
| `:clipboard` | Android Lib | `com.anytypeio.anytype.clipboard` | 3 / 1 | `core-models`, `data` | `AnytypeClipboard`, `AnytypeClipboardStorage` (protobuf blob file `anytype_clipboard`), `AnytypeUriMatcher`. |
| `:core-ai` | Android Lib | `com.anytypeio.anytype.core_ai` | 1 / 0 | `domain` | `MlKitTypeSuggestionEngine` wrapping ML Kit GenAI Prompt API (Gemini Nano / AICore) with 2.5s timeout and strict allowlist validation. |

## Presentation, UI & Widget Libraries

| Module | Type | Namespace | Main / Test Files | Internal Dependencies | Role |
|---|---|---|---|---|---|
| `:presentation` | Android Lib | `com.anytypeio.anytype.presentation` | 367 / 191 | `analytics`, `core-models`, `core-utils`, `crash-reporting`, `domain`, `library-emojifier`, `localization` | 109 ViewModels & state reducers (`editor/` 82 files, `sets/` 54, `widgets/` 41, `relations/` 35, `objects/` 29), `AppNavigation`, `NavigationViewModel`. |
| `:core-ui` | Android Lib | `com.anytypeio.anytype.core_ui` | 794 / 71 | `analytics`, `core-models`, `core-utils`, `library-emojifier`, `localization`, `presentation` | Design system tokens/components, 391 Compose icon `ImageVector`s, hybrid Compose & XML/RecyclerView editor/dataview UI, `ContentWidthExtension`. |
| `:library-emojifier` | Android Lib | `com.anytypeio.anytype.emojifier` | 11 / 1 | `core-utils`, `domain` | Unicode emoji → asset PNG mapping (`Emojifier`), `EmojiProvider`, `EmojiSuggester` with cached JSON search. |
| `:library-page-icon-picker-widget` | Android Lib | `com.anytypeio.anytype.library_page_icon_picker_widget` | 3 / 1 | `core-ui`, `core-utils`, `library-emojifier`, `presentation` | ViewBinding/RecyclerView emoji icon picker (`DocumentEmojiIconPickerAdapter`). Note: upward dep on `:presentation`. |

## Feature Modules (Compose-First, 0 Fragments, 0 Dagger Components)

| Module | Namespace | Main / Test Files | Key ViewModels / Contents | Cross-Feature Deps |
|---|---|---|---|---|
| `:feature-all-content` | `com.anytypeio.anytype.feature_allcontent` | 8 / 0 | `AllContentViewModel`, `AllContentScreen` | — |
| `:feature-chats` | `com.anytypeio.anytype.feature_chats` | 32 / 6 | `ChatViewModel`, `SelectChatIconViewModel`, chat UI | — |
| `:feature-create-object` | `com.anytypeio.anytype.feature_create_object` | 7 / 1 | `NewCreateObjectViewModel`, `CreateObjectContent` / sheet host | — |
| `:feature-date` | `com.anytypeio.anytype.feature_date` | 15 / 2 | `DateObjectViewModel`, date object UI | — |
| `:feature-discussions` | `com.anytypeio.anytype.feature_discussions` | 13 / 0 | `DiscussionViewModel`, `DiscussionScreen` | — |
| `:feature-object-type` | `com.anytypeio.anytype.feature_object_type` | 30 / 1 | `ObjectTypeViewModel`, `CreateObjectTypeViewModel`, type fields UI | `:feature-properties` (active) |
| `:feature-os-widgets` | `com.anytypeio.anytype.feature_os_widgets` | 43 / 2 | 5 Android Glance widgets, `OsWidgetsDataStore`, 4 config VMs/screens (**manifest disabled**) | — |
| `:feature-properties` | `com.anytypeio.anytype.feature_properties` | 17 / 0 | `EditTypePropertiesViewModel`, `SpacePropertiesViewModel`, add/edit UI | — |
| `:feature-search` | `com.anytypeio.anytype.feature_search` | 5 / 2 | `SearchViewModel`, `SearchTokens`, `SearchFilters`, `SearchScreen` *(no `:presentation` dep)* | — |
| `:feature-ui-settings` | `com.anytypeio.anytype.ui_settings` | 24 / 0 | `AboutApp`, `ProfileSettings`, `LogoutWarning`, `Appearance`, `ThemeApplicator` | — |
| `:feature-vault` | `com.anytypeio.anytype.feature_vault` | 19 / 5 | `VaultViewModel`, `ExitToVaultDelegate`, `VaultScreen` *(no `:presentation` dep)* | `:feature-chats` (**unused in code**) |
| `:payments` | `com.anytypeio.anytype.payments` | 19 / 16 | `BillingClientLifecycle` (Play Billing), `MembershipViewModel`, tier screens | — |
| `:gallery-experience` | `com.anytypeio.anytype.galleryexperience` | 5 / 0 | `GalleryInstallationViewModel`, gallery installation screens | — |

## Shared Infrastructure & Testing Modules

| Module | Type | Namespace | Main / Test Files | Internal Dependencies | Role |
|---|---|---|---|---|---|
| `:core-utils` | Android Lib | `com.anytypeio.anytype.core_utils` | 81 / 6 | — | Base Fragments/Sheets, `ViewStateViewModel`, DI scope annotations, `max_content_width` dimens, `applyContentWidthCap()`, `FlowExt`, `ThreadInfo`, insets helpers, `FeatureToggles`. |
| `:analytics` | Android Lib | `com.anytypeio.anytype.analytics` | 9 / 0 | — | `DefaultAnalytics`, `AmplitudeTracker` (gated by `BuildConfig.SEND_EVENTS`), `EventsDictionary`, `Props`. |
| `:crash-reporting` | Android Lib | `com.anytypeio.anytype.crash_reporting` | 2 / 0 | — | `CrashReporter` interface and `SentryCrashReporter` with `SentryTimberIntegration`. |
| `:localization` | Android Lib | `com.anytypeio.anytype.localization` | 0 / 0 *(res)* | — | `strings.xml` for default + 15 locales (`be-rBY`, `de-rDE`, `es-rES`, `fr-rFR`, `in-rID`, `it-rIT`, `ja-rJP`, `nl-rNL`, `no-rNO`, `pt-rBR`, `ru-rRU`, `tr-rTR`, `uk-rUA`, `zh-rCN`, `zh-rTW`). |
| `:test:utils` | JVM/Kotlin | — | 1 / 1 | — | Pure JVM test utilities. |
| `:test:android-utils` | Android Lib | `com.anytypeio.anytype.test_utils` | 8 / 8 | — | Android/Robolectric test helpers. |
| `:test:core-models-stub` | JVM/Kotlin | — | 8 / 0 | `core-models`, `test:utils` | Stub/builder factories for `core-models` entities. |
