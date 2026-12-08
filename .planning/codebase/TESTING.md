---
last_mapped_commit: 79d849683d0cf966b5bae4d0e50db7acb41fa844
last_mapped_at: 2026-12-08
---
# Testing Patterns and Structure

**Analysis Date:** 2026-12-08

## Test Frameworks and Libraries

- **`:androidApp` Unit Tests (`androidApp/build.gradle.kts`):**
  - `junit:junit:4.13.2` (`testImplementation(libs.junit)`)
  - `org.jetbrains.kotlinx:kotlinx-coroutines-test:1.9.0` (`testImplementation(libs.kotlinx.coroutines.test)`)
  - `app.cash.sqldelight:sqlite-driver:2.0.2` (`testImplementation(libs.sqldelight.sqlite.driver)`) for in-memory SQLite testing of `NoolDatabase`
  - `org.json:json:20240303` (`testImplementation("org.json:json:20240303")`)
- **`:shared:core-*` KMP Tests (`build-logic/src/main/kotlin/nool.kmp.library.gradle.kts`):**
  - `commonTest`: `kotlin("test")` and `kotlinx-coroutines-test:1.9.0`
  - `jvmTest`: `junit:junit:4.13.2` (and `:shared:core-index` pulls `sqldelight-sqlite-driver` via `jvmMain`)
- **No Mocking Frameworks or Robolectric:** Neither Mockito, MockK, Turbine, nor Robolectric is declared in `gradle/libs.versions.toml` or module `build.gradle.kts` files.
- **Instrumentation Test Dependencies Declared (Unused):** `androidApp/build.gradle.kts` configures `testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"` and declares `androidx-junit` (`1.2.1`), `androidx-espresso-core` (`3.6.1`), and `debugImplementation(libs.androidx.compose.ui.test.manifest)`, but no `androidApp/src/androidTest` directory exists.

## Test Directory Structure

- **`androidApp/src/test/java/com/nool/app/` (23 test files):**
  - `BiometricLockTest.kt`
  - `CalloutTest.kt`
  - `FileManagerTest.kt`
  - `FrontmatterAndTagParserTest.kt`
  - `GitCloneResumableTest.kt`
  - `GitFolderAndTaskToggleTest.kt`
  - `GitTest.kt`
  - `IndexMigrationHelperTest.kt`
  - `MarkdownFormattingHelperTest.kt`
  - `MarkdownTableTest.kt`
  - `MermaidBlockTest.kt`
  - `NoteEmbedTest.kt`
  - `NoteVersionHistoryTest.kt`
  - `PdfExportAndWidgetTest.kt`
  - `QuickSwitcherTest.kt`
  - `SearchOperatorsTest.kt`
  - `SettingsRepositoryTest.kt`
  - `ShareManagerTest.kt`
  - `TaskManagerTest.kt`
  - `TemplateManagerTest.kt`
  - `UndoRedoManagerTest.kt`
  - `VisualTableAndSlashCommandTest.kt`
  - `WikiLinkTest.kt`
- **`shared/core-model/src/commonTest/kotlin/com/nool/core/model/` (2 test files):**
  - `CalendarRecurrenceTest.kt`, `TagHierarchyTest.kt`
- **`shared/core-markdown/src/commonTest/kotlin/com/nool/core/markdown/` (5 test files):**
  - `FlashcardTest.kt`, `PasteHandlerTest.kt`, `SlashCommandTest.kt`, `SyntaxHighlighterTest.kt`, `TaskParserTest.kt`
- **`shared/core-graph/src/commonTest/kotlin/com/nool/core/graph/` (1 test file):**
  - `GraphLayoutEngineTest.kt`
- **`shared/core-templates/src/commonTest/kotlin/com/nool/core/templates/` (1 test file):**
  - `TemplateEngineTest.kt`
- **`shared/core-index/src/jvmTest/kotlin/com/nool/core/index/` (4 test files):**
  - `IndexBenchmarkTest.kt`, `JvmWatchServiceVaultWatcherTest.kt`, `NoolDatabaseTest.kt`, `SqlDelightIndexManagerTest.kt`

## Mocking, Fakes, and Test Fixtures

Because no mocking library or Robolectric is used, tests rely on constructor injection seams, JUnit temp directories, in-memory SQLite, and lightweight subclasses:

- **Constructor Seams for Android Dependencies:**
  - `FileManager(context = null, customVaultDir = vaultDir)` in `FileManagerTest.kt` bypasses `Context` by injecting a `TemporaryFolder`-backed `File`.
  - `SettingsRepository(customDataStore = testDataStore)` in `SettingsRepositoryTest.kt` uses `PreferenceDataStoreFactory.create(...)` with a `TemporaryFolder` file instead of an Android `Context` DataStore delegate.
- **`ContextWrapper` Stubs:**
  - `IndexMigrationHelperTest.kt` defines a private `TestContext(baseDbDir: File) : ContextWrapper(null)` overriding `getDatabasePath` and `deleteDatabase`.
- **In-Memory SQLDelight Driver:**
  - `SqlDelightIndexManagerTest.kt` and `IndexMigrationHelperTest.kt` create `JdbcSqliteDriver(JdbcSqliteDriver.IN_MEMORY)` and call `NoolDatabase.Schema.create(driver)` to test real SQL queries and FTS5 behavior on the JVM.
- **Coroutine Testing:**
  - Newer/shared tests use `kotlinx.coroutines.test.runTest` (`GraphLayoutEngineTest.kt`, `SqlDelightIndexManagerTest.kt`, `IndexMigrationHelperTest.kt`, `GitCloneResumableTest.kt`).
  - Older `:androidApp` tests use `kotlinx.coroutines.runBlocking` (`FileManagerTest.kt`, `SettingsRepositoryTest.kt`, `BiometricLockTest.kt`).
- **Test Naming:** Mixed style—standard camelCase (`testParseTasksWithDueDates`, `testEmptyGraph`) in `shared/*` and several `:androidApp` tests, and backticked descriptive sentences (`` `test create and read note` ``, `` `shouldLockOnForeground respects lock enabled state and 30s timeout` ``) in `FileManagerTest.kt` and `BiometricLockTest.kt`.

## Test Commands

- **CI Unit Tests (from `.gitlab-ci.yml` and `.github/workflows/release.yml`):**
  - `./gradlew testDebugUnitTest` (GitHub Actions uses `./gradlew testDebugUnitTest --no-daemon`)
- **Shared KMP Module JVM Tests:**
  - `./gradlew :shared:core-model:jvmTest :shared:core-markdown:jvmTest :shared:core-graph:jvmTest :shared:core-templates:jvmTest :shared:core-index:jvmTest` (or `./gradlew check` to run all unit tests across modules)

## Coverage and Gaps

- **Strong Coverage:**
  - Core KMP logic: markdown/frontmatter/task/flashcard/wiki-link/slash-command/syntax-highlight parsing, template engine, graph layout, tag hierarchy, calendar recurrence, and SQLDelight indexing/search/benchmarks.
  - Android data/file/git helpers: `FileManager`, `SettingsRepository`, `FrontmatterMerger`, `IndexMigrationHelper`, `TaskManager`, `TemplateManager`, `UndoRedoManager`, `ShareManager`.
- **Notable Gaps:**
  - **No Instrumented / UI Tests:** `androidApp/src/androidTest` does not exist; Compose screens (`ui/*`), `NoolNavGraph`, and `MainActivity` have no Compose UI tests.
  - **No ViewModel Unit Tests:** None of the `*ViewModel` classes (`NotesViewModel`, `NoteEditViewModel`, `GitViewModel`, `TasksViewModel`, `SearchViewModel`, `CalendarViewModel`, `GraphViewModel`, `SettingsViewModel`, `TrashViewModel`, `ShareViewModel`) have dedicated unit test files in `androidApp/src/test`.
  - **No `SyncEngineImpl` / Worker / Foreground Service Tests:** `SyncEngineImpl`, `GitSyncWorker`, `GitSyncForegroundService`, `GitCloneForegroundService`, and `TaskReminderWorker` lack unit tests.

---
*Testing analysis: 2026-12-08*
