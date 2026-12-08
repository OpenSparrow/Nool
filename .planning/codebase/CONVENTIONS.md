---
last_mapped_commit: 79d849683d0cf966b5bae4d0e50db7acb41fa844
last_mapped_at: 2026-12-08
---
# Coding Conventions

**Analysis Date:** 2026-12-08

## Language, Build, and Formatting Style

- **Kotlin Official Style:** `gradle.properties` sets `kotlin.code.style=official` across the multi-module project (`:androidApp` and `:shared:core-*`).
- **JVM & Android Targets:**
  - `androidApp/build.gradle.kts` and `build-logic/src/main/kotlin/nool.kmp.library.gradle.kts` configure `compileSdk = 35`, `minSdk = 26`, and `JavaVersion.VERSION_17` / `JvmTarget.JVM_17` (with core library desugaring enabled in `androidApp`).
  - No third-party linter or formatter plugin (such as ktlint or detekt) is configured in `build.gradle.kts` or `gradle/libs.versions.toml`.
- **Debug Diagnostics:** `androidApp/src/main/java/com/nool/app/NoolApplication.kt` enables `StrictMode.ThreadPolicy` and `StrictMode.VmPolicy` (`detectAll().penaltyLog()`) in `BuildConfig.DEBUG` builds.

## Naming and Package Conventions

- **Package Hierarchy:**
  - Android app root: `com.nool.app`, organized by layer/feature:
    - `com.nool.app.data.*` (`files`, `git`, `index`, `export`, `flashcards`, `share`, `tasks`, `templates`)
    - `com.nool.app.di` (`AppModule.kt`)
    - `com.nool.app.domain.repository` (`VaultRepository.kt`)
    - `com.nool.app.settings` (`SettingsRepository.kt`)
    - `com.nool.app.sync` (`SyncEngine.kt`, `SyncEngineImpl.kt`, `SyncStatus.kt`, `GitCloneManager.kt`, `NetworkMonitor.kt`, workers/services)
    - `com.nool.app.ui.*` (`calendar`, `components/expressive`, `editor`, `flashcards`, `git`, `graph`, `navigation`, `notes`, `search`, `settings`, `share`, `sidebar`, `tasks`, `theme`, `trash`)
  - Shared KMP modules: `com.nool.core.model`, `com.nool.core.markdown`, `com.nool.core.graph`, `com.nool.core.templates`, `com.nool.core.index` (and SQLDelight generated `com.nool.core.index.db`).
- **File and Type Naming:**
  - ViewModels are named `<Feature>ViewModel` (e.g., `NotesViewModel`, `GitViewModel`, `TasksViewModel`, `SearchViewModel`, `SettingsViewModel`, `TrashViewModel`, `ShareViewModel`, `CalendarViewModel`, `GraphViewModel`, `NoteEditViewModel`).
  - UI state data classes are named `<Feature>UiState` (e.g., `NotesUiState`, `GitUiState`, `TasksUiState`), and one-shot events/dialog states use `sealed interface` (e.g., `NotesUiEvent`, `NotesDialogState`, `GitEvent`).
  - Compose screens are top-level `@Composable` functions named `<Feature>Screen` in `<Feature>Screen.kt` (e.g., `TasksScreen` in `androidApp/src/main/java/com/nool/app/ui/tasks/TasksScreen.kt`, `NotesListScreen`, `GitStatusScreen`).
  - Repository interfaces live in `domain/repository/` (`VaultRepository`) or `data/` (`GitRepository`), with `*Impl` suffixes for concrete implementations (`VaultRepositoryImpl`, `GitRepositoryImpl`, `SyncEngineImpl`).

## Compose UI and StateFlow Patterns

- **ViewModel State Management:**
  - ViewModels expose immutable `StateFlow<*>` backed by a private `MutableStateFlow` via `.asStateFlow()`:
    - Example in `androidApp/src/main/java/com/nool/app/ui/tasks/TasksViewModel.kt`: `private val _uiState = MutableStateFlow(TasksUiState())` and `val uiState: StateFlow<TasksUiState> = _uiState.asStateFlow()`.
    - State mutations use `_uiState.update { it.copy(...) }`.
  - One-shot UI events (navigation, snackbar messages) use `MutableSharedFlow<*>` exposed via `.asSharedFlow()` (e.g., `_events` / `val events: SharedFlow<NotesUiEvent>` in `NotesViewModel.kt`, `GitEvent` in `GitViewModel.kt`).
  - `NotesViewModel` collects multiple `Flow` streams (`repository.vaultUpdates`, `settingsRepository.sortOption`, `settingsRepository.showArchived`, `settingsRepository.savedSearches`, `settingsRepository.noteLayoutMode`) inside `viewModelScope.launch` blocks in `init`.
  - Optimistic UI updates are used where appropriate, reverting on failure (e.g., `TasksViewModel.toggleTask` updates `_uiState` immediately and calls `loadTasks()` if `taskManager.toggleTask(task)` returns `false`).
- **Compose Consumption:**
  - Screens receive their `ViewModel` and navigation callbacks as parameters (e.g., `TasksScreen(viewModel: TasksViewModel, onNavigateBack: () -> Unit, onOpenNote: (String) -> Unit)`), keeping `NavHost` wiring centralized in `androidApp/src/main/java/com/nool/app/ui/navigation/NoolNavGraph.kt`.
  - State is collected in composables via `viewModel.uiState.collectAsState()`.
  - Derived/filtered lists and counts inside composables are memoized with `remember(keys...)` (e.g., `pendingCount`, `completedCount`, `filteredTasks` in `TasksScreen.kt`).

## Error Handling (`Result`, `runCatching`, and Sealed Errors)

- **Repository Boundary (`Result<T>` + `runCatching`):**
  - `VaultRepository` (`androidApp/src/main/java/com/nool/app/domain/repository/VaultRepository.kt`) and `GitRepository` (`androidApp/src/main/java/com/nool/app/data/git/GitRepository.kt`) return Kotlin `Result<T>` from `suspend` operations.
  - `VaultRepositoryImpl` (`androidApp/src/main/java/com/nool/app/data/files/VaultRepositoryImpl.kt`) wraps file/index operations in `runCatching { ... }`, sometimes nesting `runCatching { indexManager.indexFile(...) }` so indexing errors do not fail the primary file write.
  - `SqlDelightIndexManager` (`shared/core-index/src/commonMain/kotlin/com/nool/core/index/SqlDelightIndexManager.kt`) also uses `runCatching { ... }` around database indexing operations inside `withContext(ioDispatcher)`.
- **Domain Error Hierarchies:**
  - Git errors are modeled as a `sealed class GitError(val code: String, message: String, cause: Throwable? = null) : Exception(message, cause)` in `androidApp/src/main/java/com/nool/app/data/git/GitError.kt`, with typed variants (`Network`, `Auth`, `Conflict`, `NotARepo`, `DirtyTree`, `NonFastForward`, `LockHeld`, `Cancelled`, `Unknown`).
  - Sync state and failures are modeled as `sealed interface SyncStatus` in `androidApp/src/main/java/com/nool/app/sync/SyncStatus.kt` (`Idle`, `Syncing`, `Synced`, `Offline`, `Conflict`, `AuthError`, `Error(code, message)`).

## Dependency Injection (Koin)

- **Setup:** Koin (`io.insert-koin:koin-android`, `koin-androidx-compose`, version `3.5.6`) is started in `NoolApplication.onCreate()` with `androidLogger(Level.ERROR)` and `modules(appModule)`.
- **Module Definition (`androidApp/src/main/java/com/nool/app/di/AppModule.kt`):**
  - Data sources, managers, repositories, and sync engines are registered as `single { ... }`, binding interfaces explicitly where abstracted (`single<VaultWatcher> { ... }`, `single<VaultRepository> { ... }`, `single<GitRepository> { ... }`, `single<SyncEngine> { ... }`).
  - `NoolDatabase` is constructed in `appModule` with an `AndroidSqliteDriver.Callback` (`nool_index_v5.db`) that performs self-healing `CREATE TABLE IF NOT EXISTS` / `CREATE INDEX IF NOT EXISTS` / FTS5 `note_fts` virtual table and trigger setup in `onOpen`.
  - ViewModels are registered with `viewModel { ... }`, using parameterized lambdas for navigation arguments (e.g., `viewModel { (folder: String) -> NotesViewModel(...) }`, `viewModel { (notePath: String) -> NoteEditViewModel(...) }`, `viewModel { (initialTag: String?, initialQuery: String?) -> SearchViewModel(...) }`).
  - In `NoolNavGraph.kt`, ViewModels are resolved with `koinViewModel(...)`, passing `parameters = { parametersOf(...) }` and explicit `key` values when scoped per route argument (e.g., `key = "notes_$decodedFolder"`).

## Resource and Theme Conventions

- **Material 3 Theme (`androidApp/src/main/java/com/nool/app/ui/theme/`):**
  - `Theme.kt` defines `NoolTheme(darkTheme, dynamicColor, pureBlack, palette, content)`, supporting Android 12+ (`Build.VERSION_CODES.S`) dynamic color, 7 static `ThemePalette` schemes defined in `Palettes.kt` (`DEFAULT`, `EMERALD`, `ROSE`, `AMBER`, `OBSIDIAN`, `NORD`, `OCEAN`), and an AMOLED `ColorScheme.toPureBlack()` transformation.
  - Expressive surface hierarchy is exposed via `ColorScheme.tonalTiers: TonalPaletteTiers` (`surfaceLowest`, `surfaceLow`, `surfaceContainer`, `surfaceHigh`, `surfaceHighest`).
  - `Color.kt` defines light, dark, and pure-black color tokens; `Type.kt` defines Material 3 `Typography`; `Theme.kt` defines `NoolShapes` backed by `Dimens` corner tokens.
- **Dimension Tokens (`Dimens.kt`):**
  - Spacing (`Spacing4`..`Spacing32` plus semantic aliases `SpacingXSmall`..`SpacingXLarge`), touch target (`MinTouchTarget = 48.dp`), corner radii (`CornerXSmall`..`CornerFull`), icon sizes, and elevation tiers are centralized in `object Dimens` and referenced in UI screens (e.g., `Dimens.*` in `TasksScreen.kt`).
- **Android Resources (`androidApp/src/main/res/`):**
  - XML resources cover app/widget infrastructure: `values/strings.xml`, `values/colors.xml`, `values/themes.xml`, `layout/widget_quick_note.xml`, `drawable/widget_background.xml`, `drawable/widget_button_bg.xml`, `drawable/ic_launcher_foreground.xml`, `xml/file_paths.xml`, `xml/quick_note_widget_info.xml`, and `mipmap-anydpi-v26/ic_launcher*.xml`. UI styling itself is driven by Compose `MaterialTheme` rather than XML styles.

---
*Conventions analysis: 2026-12-08*
