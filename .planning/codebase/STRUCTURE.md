---
last_mapped_commit: 79d849683d0cf966b5bae4d0e50db7acb41fa844
last_mapped_at: 2026-12-08
---
# Codebase Structure

**Analysis Date:** 2026-12-08

## Directory Layout

```
Nool/
├── build-logic/                          # Gradle convention plugins
│   └── src/main/kotlin/
│       └── nool.kmp.library.gradle.kts   # Shared KMP (Android + JVM) library configuration
├── gradle/
│   └── libs.versions.toml                # Centralized dependency & plugin version catalog
├── shared/                               # Kotlin Multiplatform shared modules
│   ├── core-model/                       # Domain models (VaultItem, IndexedNote, Graph, Calendar, Tags)
│   ├── core-markdown/                    # Markdown, frontmatter, wikilinks, tasks, flashcards, callouts
│   ├── core-graph/                       # Force-directed graph layout engine
│   ├── core-templates/                   # Template interpolation engine
│   └── core-index/                       # SQLDelight schema, FTS5 index manager, SearchQueryParser, VaultWatcher
├── androidApp/                           # Android application module (Jetpack Compose, Koin, JGit)
│   ├── src/main/
│   │   ├── AndroidManifest.xml           # Permissions, MainActivity, Foreground Services, FileProvider, Widget
│   │   ├── java/com/nool/app/            # Application source code
│   │   └── res/                          # Drawables, widget layouts/XML, values, FileProvider paths
│   └── src/test/java/com/nool/app/       # JVM unit tests for Android app
├── docs/                                 # Project documentation (ARCHITECTURE.md, DECISIONS.md, etc.)
├── settings.gradle.kts                   # Gradle module includes (:androidApp, :shared:core-*)
└── build.gradle.kts                      # Root Gradle build configuration
```

## Key Module & Package Locations

### Shared KMP Modules (`shared/`)

- **`shared/core-model/src/commonMain/kotlin/com/nool/core/model/`**
  - `VaultItem.kt`, `IndexedNote.kt`, `GraphModels.kt`, `CalendarModels.kt`, `TagHierarchy.kt`
  - Tests in `shared/core-model/src/commonTest/kotlin/com/nool/core/model/`
- **`shared/core-markdown/src/commonMain/kotlin/com/nool/core/markdown/`**
  - `FrontmatterAndTagParser.kt`, `WikiLinkParser.kt`, `TaskParser.kt`, `CalloutParser.kt`, `FlashcardParser.kt`, `SpacedRepetitionScheduler.kt`, `SyntaxHighlighter.kt`, `PasteHandler.kt`, `SlashCommand.kt`, `NoteEmbedHelper.kt`
  - Tests in `shared/core-markdown/src/commonTest/kotlin/com/nool/core/markdown/`
- **`shared/core-graph/src/commonMain/kotlin/com/nool/core/graph/`**
  - `GraphLayoutEngine.kt`
  - Tests in `shared/core-graph/src/commonTest/kotlin/com/nool/core/graph/`
- **`shared/core-templates/src/commonMain/kotlin/com/nool/core/templates/`**
  - `TemplateEngine.kt`
  - Tests in `shared/core-templates/src/commonTest/kotlin/com/nool/core/templates/`
- **`shared/core-index/src/`**
  - `commonMain/sqldelight/com/nool/core/index/db/NoolIndex.sq` (SQLDelight schema & queries)
  - `commonMain/kotlin/com/nool/core/index/` (`SqlDelightIndexManager.kt`, `LinkResolver.kt`, `SearchQueryParser.kt`, `VaultWatcher.kt`)
  - `jvmMain/kotlin/com/nool/core/index/JvmWatchServiceVaultWatcher.kt`
  - Tests in `shared/core-index/src/jvmTest/kotlin/com/nool/core/index/`

### Android App (`androidApp/src/main/java/com/nool/app/`)

- **App Entry & DI:**
  - `NoolApplication.kt`, `MainActivity.kt`
  - `di/AppModule.kt`
- **Domain:**
  - `domain/repository/VaultRepository.kt`
- **Data Layer (`data/`):**
  - `data/files/` — `FileManager.kt`, `VaultRepositoryImpl.kt`
  - `data/index/` — `IndexManager.kt`, `AndroidFileObserverVaultWatcher.kt`, `IndexMigrationHelper.kt`, `ModelMappers.kt`, `NoteEntity.kt`
  - `data/git/` — `GitRepository.kt`, `GitRepositoryImpl.kt`, `GitModels.kt`, `GitError.kt`, `GitCredentialsStore.kt`, `GitCloneNotificationHelper.kt`, `SshSessionFactoryImpl.kt`, `FrontmatterMerger.kt`
  - `data/export/PdfExporter.kt`, `data/flashcards/FlashcardManager.kt`, `data/share/ShareManager.kt`, `data/tasks/TaskManager.kt`, `data/templates/TemplateManager.kt`
- **Background Sync, Tasks, Security, Settings & Widget:**
  - `sync/` — `SyncEngine.kt`, `SyncEngineImpl.kt`, `SyncStatus.kt`, `NetworkMonitor.kt`, `GitSyncForegroundService.kt`, `GitCloneForegroundService.kt`, `GitCloneManager.kt`, `GitSyncWorker.kt`
  - `tasks/` — `TaskReminderScheduler.kt`, `TaskReminderWorker.kt`
  - `security/BiometricHelper.kt`
  - `settings/SettingsRepository.kt`
  - `widget/QuickNoteWidgetProvider.kt`
- **UI Layer (`ui/`):**
  - `ui/navigation/` — `Screen.kt`, `NoolNavGraph.kt`, `quickswitcher/` (`QuickSwitcherDialog.kt`, `QuickSwitcherEngine.kt`)
  - `ui/notes/` — `NotesListScreen.kt`, `NotesViewModel.kt`, `NoteDetailScreen.kt`, `NoteEditViewModel.kt`, `components/` (`BacklinksSheet.kt`, `SlashCommandPopup.kt`, `VaultComponents.kt`, `VaultDialogs.kt`, `WikiLinkAutocompletePopup.kt`)
  - `ui/editor/` — `MarkdownRenderer.kt`, `MarkdownToolbar.kt`, `MarkdownFormattingHelper.kt`, `UndoRedoManager.kt`, `audio/`, `callout/`, `embed/`, `math/`, `mermaid/`, `table/`
  - `ui/graph/` — `GraphScreen.kt`, `GraphViewModel.kt`, `GraphCanvas.kt`, `GraphLayoutEngine.kt`
  - `ui/search/` — `SearchScreen.kt`, `SearchViewModel.kt`
  - `ui/calendar/` — `CalendarScreen.kt`, `CalendarViewModel.kt`, `CalendarViewDialog.kt`, `EventEditSheet.kt`, `CalendarReminderScheduler.kt`
  - `ui/tasks/` — `TasksScreen.kt`, `TasksViewModel.kt`, `TasksDashboardDialog.kt`
  - `ui/git/` — `GitViewModel.kt`, `GitSetupScreen.kt`, `GitStatusScreen.kt`, `GitHistoryScreen.kt`, `GitConflictScreen.kt`, `GitSettingsScreen.kt`, `GitStatusChip.kt`, `GitSyncLogSheet.kt`
  - `ui/settings/`, `ui/trash/`, `ui/share/`, `ui/flashcards/`, `ui/properties/`, `ui/sidebar/`, `ui/sidepanel/`
  - `ui/components/expressive/` — Shared expressive Material 3 UI components
  - `ui/theme/` — `Color.kt`, `Dimens.kt`, `Palettes.kt`, `Theme.kt`, `Type.kt`

## Naming Conventions

- **Modules:** Kebab-case under `shared/` (`core-model`, `core-markdown`, `core-graph`, `core-templates`, `core-index`), mapped to packages `com.nool.core.<name>`.
- **Packages:** `com.nool.app.<layer>.<feature>` for Android app code; `com.nool.core.<module>` for shared KMP modules.
- **UI & ViewModels:** `<Feature>Screen.kt`, `<Feature>ViewModel.kt`, `<Feature>UiState`, `<Feature>UiEvent` / `<Feature>Event`, `<Feature>Dialog.kt` / `<Feature>Sheet.kt`.
- **Data & Sync:** `<Feature>Repository.kt` + `<Feature>RepositoryImpl.kt` for repository abstractions; `<Feature>Manager.kt` for specialized domain/file helpers (`FileManager`, `IndexManager`, `TaskManager`, `TemplateManager`, `FlashcardManager`, `ShareManager`, `GitCloneManager`).
- **Tests:** `<Subject>Test.kt` in `androidApp/src/test/java/com/nool/app/`, `shared/<module>/src/commonTest/...`, or `shared/core-index/src/jvmTest/...`.

## Where to Add New Features

- **Cross-platform domain logic / parsers / models:** Add to the appropriate `:shared:core-*` module under `shared/core-*/src/commonMain/kotlin/com/nool/core/<module>/` with unit tests in `commonTest`.
- **Database tables or FTS/SQL queries:** Add DDL and named queries to `shared/core-index/src/commonMain/sqldelight/com/nool/core/index/db/NoolIndex.sq` (and mirror self-healing `CREATE TABLE IF NOT EXISTS` statements in `androidApp/src/main/java/com/nool/app/di/AppModule.kt`), then expose query helpers in `SqlDelightIndexManager.kt` and `IndexManager.kt`.
- **Vault operations:** Extend `VaultRepository` (`domain/repository/VaultRepository.kt`) and implement in `VaultRepositoryImpl` (`data/files/VaultRepositoryImpl.kt`).
- **New Android screen:**
  1. Create `ui/<feature>/<Feature>Screen.kt` and `ui/<feature>/<Feature>ViewModel.kt`.
  2. Register the `viewModel` in `appModule` (`androidApp/src/main/java/com/nool/app/di/AppModule.kt`).
  3. Add a `Screen` route in `ui/navigation/Screen.kt` and wire the `composable(...)` destination in `ui/navigation/NoolNavGraph.kt`.
- **Background work / services:** Add WorkManager workers or Foreground Services under `sync/` or `tasks/` and register Android services/receivers in `androidApp/src/main/AndroidManifest.xml`.

---
*Structure analysis: 2026-12-08*
