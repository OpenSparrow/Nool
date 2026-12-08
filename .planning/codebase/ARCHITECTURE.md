---
last_mapped_commit: 79d849683d0cf966b5bae4d0e50db7acb41fa844
last_mapped_at: 2026-12-08
---
# Architecture

**Analysis Date:** 2026-12-08

## Pattern Overview

Nool follows a **local-first, multi-module Kotlin Multiplatform (KMP) + Android** architecture built around **MVVM with Unidirectional Data Flow (UDF)**, **Jetpack Compose** UI, **Koin** dependency injection, and **SQLDelight** FTS5 indexing.

- **Source of Truth:** Plain `.md` files stored in the local vault directory (`FileManager.vaultRoot`) are the canonical source of truth. The SQLite index (`nool_index_v5.db`) is a disposable, rebuildable cache kept in sync via repository mutations, `IndexManager.syncIndex()`, and `VaultWatcher`.
- **UI & State Management (UDF):** Screens observe immutable `StateFlow<*UiState>` and one-shot `SharedFlow<*Event>` streams exposed by `androidx.lifecycle.ViewModel` subclasses (e.g., `NotesViewModel` exposes `uiState: StateFlow<NotesUiState>` and `events: SharedFlow<NotesUiEvent>`). User actions invoke methods on the ViewModel, which delegate to repositories/managers and update state atomically.
- **Dependency Injection:** Koin (`startKoin` in `NoolApplication`) wires singletons and `viewModel` factories in `appModule` (`androidApp/src/main/java/com/nool/app/di/AppModule.kt`).

## Layers

### 1. Entry Points & App Shell (`androidApp`)

- **`NoolApplication`** (`androidApp/src/main/java/com/nool/app/NoolApplication.kt`): `Application` subclass that configures `StrictMode` in `BuildConfig.DEBUG` and initializes Koin with `appModule`.
- **`MainActivity`** (`androidApp/src/main/java/com/nool/app/MainActivity.kt`): `FragmentActivity` host enabling edge-to-edge rendering, handling `ACTION_SEND`/`ACTION_SEND_MULTIPLE` share intents (`ShareManager` + `ShareViewModel`) and home-screen widget quick-note intents (`QuickNoteWidgetProvider`), enforcing biometric lock (`BiometricHelper`), observing theme preferences from `SettingsRepository`, and running post-first-frame background initialization on `Dispatchers.IO` (`FileManager.ensureVaultInitialized()`, `IndexMigrationHelper.performMigrationIfNeeded()`, `IndexManager.syncIndex()`, `SyncEngine.startFileObserver()`, and conditional `SyncEngine.startAutoSync()`).
- **`AppModule`** (`androidApp/src/main/java/com/nool/app/di/AppModule.kt`): Koin module defining `FileManager`, `NoolDatabase` (via `AndroidSqliteDriver` with self-healing `onOpen` DDL for `notes`, `links`, `calendar_events`, `note_fts`, and FTS5 sync triggers `notes_ai`/`notes_ad`/`notes_au`), `SqlDelightIndexManager`, `VaultWatcher` (`AndroidFileObserverVaultWatcher`), `IndexManager`, `SettingsRepository`, `VaultRepository` (`VaultRepositoryImpl`), feature managers, Git/Sync singletons, and all 10 ViewModels.
- **`NoolNavGraph`** (`androidApp/src/main/java/com/nool/app/ui/navigation/NoolNavGraph.kt`) & **`Screen`** (`androidApp/src/main/java/com/nool/app/ui/navigation/Screen.kt`): Jetpack Compose `NavHost` routing across `NotesList`, `NoteDetail`, `Tasks`, `Calendar`, `Trash`, `Graph`, `Search`, `Settings`, and Git screens (`GitSetup`, `GitStatus`, `GitHistory`, `GitConflict`, `GitSettings`) using `koinViewModel(...)` with URL-encoded path/folder/query arguments.

### 2. UI Layer (`androidApp/src/main/java/com/nool/app/ui/`)

- **Screens & Feature Components:** Jetpack Compose + Material 3 screens organized by feature (`notes/`, `editor/`, `graph/`, `search/`, `calendar/`, `tasks/`, `git/`, `settings/`, `trash/`, `share/`, `flashcards/`, `properties/`, `sidebar/`, `sidepanel/`).
- **Expressive UI Kit:** Reusable Material 3 components in `androidApp/src/main/java/com/nool/app/ui/components/expressive/` (`FloatingPillNavDock.kt`, `GroupedCardContainer.kt`, `PillListItem.kt`, `ScallopedFlowerButton.kt`, `ScallopedFlowerShape.kt`, `SegmentedButtonRow.kt`).
- **Theme:** `NoolTheme` (`androidApp/src/main/java/com/nool/app/ui/theme/Theme.kt`) supporting dynamic color, pure black mode, and custom palettes (`Palettes.kt`, `Color.kt`, `Type.kt`, `Dimens.kt`).
- **Rich Renderers:** `MarkdownRenderer.kt` (CommonMark + GFM + WikiLinks + Callouts + Embeds), `MathRenderer.kt` (KaTeX), `MermaidRenderer.kt` (WebView), and audio/table editors under `ui/editor/`.

### 3. ViewModel Layer (`androidApp/src/main/java/com/nool/app/ui/`)

- `NotesViewModel` (`ui/notes/NotesViewModel.kt`) & `NoteEditViewModel` (`ui/notes/NoteEditViewModel.kt`)
- `SearchViewModel` (`ui/search/SearchViewModel.kt`)
- `GraphViewModel` (`ui/graph/GraphViewModel.kt`)
- `CalendarViewModel` (`ui/calendar/CalendarViewModel.kt`)
- `TasksViewModel` (`ui/tasks/TasksViewModel.kt`)
- `GitViewModel` (`ui/git/GitViewModel.kt`)
- `SettingsViewModel` (`ui/settings/SettingsViewModel.kt`)
- `TrashViewModel` (`ui/trash/TrashViewModel.kt`)
- `ShareViewModel` (`ui/share/ShareViewModel.kt`)

### 4. Domain / Repository Layer (`androidApp/src/main/java/com/nool/app/domain/`)

- **`VaultRepository`** (`androidApp/src/main/java/com/nool/app/domain/repository/VaultRepository.kt`): Core repository interface abstracting vault CRUD, trash management, attachments, FTS5 search, tag aggregation, backlinks/unlinked mentions, wiki-link resolution, graph data, and task toggling, plus `vaultUpdates: Flow<Unit>` change notifications.

### 5. Data, Indexing & Sync Layer (`androidApp/src/main/java/com/nool/app/data/`, `sync/`, `settings/`)

- **Filesystem:** `FileManager` (`data/files/FileManager.kt`) performs path-traversal-safe (`resolveSafe`) file operations in `filesDir/vault`, `.trash` (with `manifest.json`), and `attachments`. `VaultRepositoryImpl` (`data/files/VaultRepositoryImpl.kt`) coordinates `FileManager` writes with `IndexManager` updates and emits on `vaultUpdates`.
- **Indexing:** `IndexManager` (`data/index/IndexManager.kt`) scans `.md` files and delegates parsing/storage to `SqlDelightIndexManager` (`shared/core-index`). `AndroidFileObserverVaultWatcher` (`data/index/AndroidFileObserverVaultWatcher.kt`) implements `VaultWatcher` via Android `FileObserver` (API 29+). `IndexMigrationHelper` handles index migrations on startup.
- **Feature Managers:** `TemplateManager` (`data/templates/TemplateManager.kt`), `FlashcardManager` (`data/flashcards/FlashcardManager.kt`), `TaskManager` (`data/tasks/TaskManager.kt`), `ShareManager` (`data/share/ShareManager.kt`), `PdfExporter` (`data/export/PdfExporter.kt`).
- **Git & Background Sync:** `GitRepository` / `GitRepositoryImpl` (`data/git/GitRepository.kt`, `GitRepositoryImpl.kt`) wrap JGit + MWiede JSch (`SshSessionFactoryImpl.kt`) with `GitCredentialsStore` and `FrontmatterMerger`. `SyncEngine` / `SyncEngineImpl` (`sync/SyncEngine.kt`, `SyncEngineImpl.kt`) orchestrate auto-sync, conflict detection, and `NetworkMonitor`, backed by `GitSyncForegroundService`, `GitCloneForegroundService`, and `GitSyncWorker` (WorkManager).
- **Preferences:** `SettingsRepository` (`settings/SettingsRepository.kt`) persists app preferences via Jetpack DataStore.

### 6. Shared KMP Library Modules (`shared/`)

All shared modules apply the `nool.kmp.library` convention plugin (`build-logic/src/main/kotlin/nool.kmp.library.gradle.kts`), targeting `androidTarget` and `jvm` (JVM 17, Android `minSdk = 26`, `compileSdk = 35`):
- **`:shared:core-model`** (`com.nool.core.model`): Pure Kotlin domain models (`VaultItem`, `IndexedNote`, `GraphModels`, `CalendarModels`, `TagHierarchy`).
- **`:shared:core-markdown`** (`com.nool.core.markdown`): Depends on `:shared:core-model` and CommonMark (`commonmark`, `commonmark-ext-gfm-tables`, `commonmark-ext-gfm-strikethrough`). Houses `FrontmatterAndTagParser`, `WikiLinkParser`, `TaskParser`, `CalloutParser`, `FlashcardParser`, `SpacedRepetitionScheduler`, `SyntaxHighlighter`, `PasteHandler`, `SlashCommand`, and `NoteEmbedHelper`.
- **`:shared:core-graph`** (`com.nool.core.graph`): Depends on `:shared:core-model`. Implements `GraphLayoutEngine` (force-directed layout).
- **`:shared:core-templates`** (`com.nool.core.templates`): Depends on `:shared:core-model` and `kotlinx-datetime`. Implements `TemplateEngine`.
- **`:shared:core-index`** (`com.nool.core.index`): Depends on `:shared:core-model` and `:shared:core-markdown`. Defines SQLDelight schema `NoolDatabase` (`shared/core-index/src/commonMain/sqldelight/com/nool/core/index/db/NoolIndex.sq`), `SqlDelightIndexManager`, `LinkResolver`, `SearchQueryParser`, `VaultWatcher` interface, and `JvmWatchServiceVaultWatcher` (JVM `WatchService` implementation).

## Data Flow

### Note Mutation & Indexing Flow

1. User edits or creates a note in Compose UI (`NoteDetailScreen` / `NotesListScreen`) -> ViewModel (`NoteEditViewModel` / `NotesViewModel`).
2. ViewModel calls `VaultRepository` (`VaultRepositoryImpl`).
3. `VaultRepositoryImpl` writes `.md` content to disk via `FileManager` (source of truth), then calls `IndexManager.indexFile(...)`.
4. `IndexManager` delegates to `SqlDelightIndexManager.indexNoteContent(...)`, which parses frontmatter/tags (`FrontmatterAndTagParser`) and wikilinks (`WikiLinkParser`) and executes `upsertNote` / `insertLink` in `NoolDatabase`.
5. SQLite triggers (`notes_ai`, `notes_ad`, `notes_au`) automatically update the external-content FTS5 virtual table `note_fts`.
6. `VaultRepositoryImpl.notifyChanged()` emits `Unit` on `vaultUpdates: Flow<Unit>`, causing active ViewModels to refresh their `StateFlow` UI states.

### External Filesystem / Git Sync Flow

1. `SyncEngineImpl` (triggered manually, periodically, or via `GitSyncForegroundService` / `GitSyncWorker`) pulls/pushes via `GitRepositoryImpl` and merges frontmatter via `FrontmatterMerger`.
2. External disk mutations are observed by `VaultWatcher` (`AndroidFileObserverVaultWatcher` on Android) or reconciled by `IndexManager.syncIndex()`, updating `NoolDatabase` incrementally by comparing `lastModified` and `size`.

## Key Abstractions

- `VaultRepository` (`androidApp/src/main/java/com/nool/app/domain/repository/VaultRepository.kt`) — unified repository boundary for UI/ViewModels over filesystem and index operations.
- `VaultWatcher` (`shared/core-index/src/commonMain/kotlin/com/nool/core/index/VaultWatcher.kt`) — cross-platform filesystem observer abstraction (`AndroidFileObserverVaultWatcher` on Android, `JvmWatchServiceVaultWatcher` on JVM).
- `GitRepository` (`androidApp/src/main/java/com/nool/app/data/git/GitRepository.kt`) & `SyncEngine` (`androidApp/src/main/java/com/nool/app/sync/SyncEngine.kt`) — Git operations and sync orchestration abstractions.
- `SqlDelightIndexManager` (`shared/core-index/src/commonMain/kotlin/com/nool/core/index/SqlDelightIndexManager.kt`) — shared KMP database indexing, FTS5 search, link resolution, and calendar event persistence manager.

---
*Architecture analysis: 2026-12-08*
