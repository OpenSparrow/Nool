---
last_mapped_commit: 79d849683d0cf966b5bae4d0e50db7acb41fa844
last_mapped_at: 2026-12-08
---
# Codebase Concerns & Technical Debt

**Analysis Date:** 2026-12-08

## 1. Tech Debt & Cleanup

- **Leftover Room / KSP Configuration**: Room dependencies (`androidx-room-runtime`, `androidx-room-ktx`, `androidx-room-compiler`) remain declared in `gradle/libs.versions.toml` and `alias(libs.plugins.ksp)` is still applied in `androidApp/build.gradle.kts`, even though the index migrated to SQLDelight. Stale Room KSP generated outputs (`IndexDao_Impl.java`, `NoolDatabase_Impl.java`) also remain under `androidApp/build/`.
- **Duplicated SQLDelight Schema DDL in `AppModule`**: `androidApp/src/main/java/com/nool/app/di/AppModule.kt` duplicates the full `CREATE TABLE IF NOT EXISTS`, `CREATE INDEX IF NOT EXISTS`, `CREATE VIRTUAL TABLE IF NOT EXISTS note_fts`, and FTS5 trigger DDL inside `AndroidSqliteDriver.Callback.onOpen` instead of relying solely on `shared/core-index/src/commonMain/sqldelight/com/nool/core/index/db/NoolIndex.sq`. Any schema change requires manual synchronization across both files.
- **Duplicated Directory-Walk Logic**: `IndexManager.syncIndex()`, `IndexManager.rebuildIndex()` (`androidApp/src/main/java/com/nool/app/data/index/IndexManager.kt`), and `IndexMigrationHelper.performMigrationIfNeeded()` (`androidApp/src/main/java/com/nool/app/data/index/IndexMigrationHelper.kt`) each implement their own recursive `scanDir` / `scan` helper skipping `.` and `attachments`.
- **Dual `FileObserver` Implementations**: Both `AndroidFileObserverVaultWatcher` (`androidApp/src/main/java/com/nool/app/data/index/AndroidFileObserverVaultWatcher.kt`) and `SyncEngineImpl.startVaultFileObserver()` (`androidApp/src/main/java/com/nool/app/sync/SyncEngineImpl.kt`) instantiate separate Android `FileObserver` instances on the vault directory.
- **Alpha Security Dependencies**: `gradle/libs.versions.toml` pins `securityCrypto = "1.1.0-alpha06"` and `biometric = "1.2.0-alpha05"`.
- **Duplicate ProGuard WorkManager Rules**: `androidApp/proguard-rules.pro` defines `# WorkManager` rules twice (lines 37–42 and 68–70).

---

## 2. Potential Bugs & Fragile Areas

### Indexing & File Operations

- **Path Traversal Prefix Edge Case in `FileManager.resolveSafe`**: `androidApp/src/main/java/com/nool/app/data/files/FileManager.kt` checks `!canonicalFile.startsWith(canonicalRoot)` without ensuring a trailing `File.separator` (or equality with `canonicalRoot`). A sibling directory whose name shares `vaultRoot.name` as a prefix would pass the check.
- **Data Loss Risk on `atomicWrite` Fallback**: Both `IndexManager.atomicWrite` (`androidApp/src/main/java/com/nool/app/data/index/IndexManager.kt`) and `FileManager` write to a `.tmp` file and fall back to `file.delete(); temp.renameTo(file)`. If `file.delete()` succeeds and the second `renameTo` fails, the original file is lost and the `.tmp` file is left behind.
- **Transient Read Failure Wipes Indexed Note Content**: `IndexManager.indexFile` (`androidApp/src/main/java/com/nool/app/data/index/IndexManager.kt`) catches read exceptions with `try { file.readText() } catch (e: Exception) { "" }`, which overwrites the note's indexed content and deletes its links in SQLDelight on a transient I/O error.
- **Silent Exception Swallowing**:
  - `SqlDelightIndexManager.removeNote` (`shared/core-index/src/commonMain/kotlin/com/nool/core/index/SqlDelightIndexManager.kt`) wraps deletions in `runCatching { ... }` with no failure handler.
  - `VaultRepositoryImpl.createNote` and `saveNoteContent` (`androidApp/src/main/java/com/nool/app/data/files/VaultRepositoryImpl.kt`) wrap `indexManager.indexFile(...)` in `runCatching { ... }` with no error propagation or logging.
  - `AppModule.kt` catches FTS5 virtual table/trigger creation exceptions in `onOpen` with `e.printStackTrace()`, which can leave FTS5 missing while the app continues running.
- **Non-Atomic Index/Filesystem Ordering in `VaultRepositoryImpl`**: `renameItem` and `moveItem` (`androidApp/src/main/java/com/nool/app/data/files/VaultRepositoryImpl.kt`) call `indexManager.removeFile(relativePath)` *before* `fileManager.renameItem` / `moveItem`. If the filesystem operation fails, the index entry has already been deleted. Additionally, folder renames/moves do not update wiki-links for notes inside the folder or remove stale nested paths from the index.
- **`createdTimestamp` Overwritten on Upsert**: `SqlDelightIndexManager.indexNoteContent` (`shared/core-index/src/commonMain/kotlin/com/nool/core/index/SqlDelightIndexManager.kt`) sets `createdTimestamp = lastModified` on every upsert rather than preserving the original creation timestamp.
- **Wrong Default Dispatcher in `SqlDelightIndexManager`**: `SqlDelightIndexManager` (`shared/core-index/src/commonMain/kotlin/com/nool/core/index/SqlDelightIndexManager.kt`) defaults `ioDispatcher` to `Dispatchers.Default`, and `AppModule.kt` constructs it without passing `Dispatchers.IO`. Blocking SQLite operations therefore run on the CPU-bound `Default` pool unless wrapped by a caller.

### Git & Sync

- **Hardcoded `"main"` Branch in `SyncEngineImpl`**: `SyncEngineImpl.triggerSyncNow()` (`androidApp/src/main/java/com/nool/app/sync/SyncEngineImpl.kt`) hardcodes `"main"` for `gitRepository.pull(...)` and `gitRepository.push(...)`, breaking sync for repositories using `master` or custom default branches.
- **Full Rebuild on Every Sync**: `SyncEngineImpl.triggerSyncNow()` calls `indexManager.rebuildIndex()` (full vault clear and re-index) after every sync instead of incremental `syncIndex()`.
- **Non-Interactive SSH Host Key Check (`"ask"`)**: `SshSessionFactoryImpl.configure` (`androidApp/src/main/java/com/nool/app/data/git/SshSessionFactoryImpl.kt`) sets `StrictHostKeyChecking = "ask"` when `known_hosts` is empty, without configuring a JSch `UserInfo` prompt handler, which causes headless SSH connections to fail rather than prompt on first use.
- **Swallowed Checkout Error in `CONNECT_AND_FETCH`**: `GitRepositoryImpl.clone` (`androidApp/src/main/java/com/nool/app/data/git/GitRepositoryImpl.kt`) catches and ignores all `Exception`s during initial branch checkout in `CloneStrategy.CONNECT_AND_FETCH`.
- **Unsynchronized `activeConflicts` Set**: `SyncEngineImpl.activeConflicts` (`androidApp/src/main/java/com/nool/app/sync/SyncEngineImpl.kt`) is a `mutableSetOf<String>()` mutated inside `triggerSyncNow` (under `syncMutex`) and `resolveConflict` (not under `syncMutex`) and read in `listConflicts()`.

### UI, Rendering & Export

- **32-Bit Hash Collision Risk in `MermaidCache`**: `MermaidDiagramCard` (`androidApp/src/main/java/com/nool/app/ui/editor/mermaid/MermaidRenderer.kt`) keys `MermaidCache` by `"${code.hashCode()}_${if (isDark) 1 else 0}"`, which can collide on distinct diagrams.
- **Long-Word Overflow in `PdfExporter`**: `PdfExporter.exportNoteToPdf` (`androidApp/src/main/java/com/nool/app/data/export/PdfExporter.kt`) splits paragraphs on `" "` only; unbroken strings (e.g., long URLs) wider than `usableWidth` are drawn past the right page margin.

---

## 3. Security & ProGuard Considerations

- **Plaintext Credential Fallback in `GitCredentialsStore`**: `androidApp/src/main/java/com/nool/app/data/git/GitCredentialsStore.kt` wraps `EncryptedSharedPreferences.create(...)` in `try/catch` and silently falls back to unencrypted `context.getSharedPreferences("nool_git_fallback_prefs", Context.MODE_PRIVATE)`. If Android KeyStore fails or is invalidated, Git PATs, SSH private keys, and passphrases are stored in plaintext XML without notifying the user.
- **Android Auto Backup Enabled Without Exclusions**: `androidApp/src/main/AndroidManifest.xml` sets `android:allowBackup="true"` without `android:fullBackupContent` or `android:dataExtractionRules` exclusions, risking backup of `nool_git_fallback_prefs` or KeyStore-bound `EncryptedSharedPreferences` (which fails decryption on restore).
- **Release Signing Fallback to Debug Keystore**: `androidApp/build.gradle.kts` falls back to `~/.android/debug.keystore` with password `"android"` for the `release` signing config when `KEYSTORE_FILE` is unset.
- **Overly Broad ProGuard `-keep` Rules**: `androidApp/proguard-rules.pro` keeps all classes and members in `com.nool.** { *; }`, `io.insert.koin.**`, `app.cash.sqldelight.**`, `androidx.datastore.**`, `androidx.compose.**`, `androidx.work.**`, `org.eclipse.jgit.**`, `com.jcraft.jsch.**`, and `org.bouncycastle.**`. Keeping `com.nool.** { *; }` disables shrinking and obfuscation for all app and shared code, inflating APK size and exposing symbol names.
- **WebView File/Content Access with JS Bridge**: `MermaidRenderer.kt` enables `settings.javaScriptEnabled = true`, `settings.allowFileAccess = true`, `settings.allowContentAccess = true`, and registers `addJavascriptInterface(..., "AndroidBridge")` in `MermaidDiagramCard`.
- **Note Path Logged to Stdout**: `SqlDelightIndexManager.indexNoteContent` (`shared/core-index/src/commonMain/kotlin/com/nool/core/index/SqlDelightIndexManager.kt`) calls `println("Warning: failed to index note '$cleanRelative': $e")`, which logs note paths/titles in conflict with `docs/SECURITY.md` ("Never Log User Content").
- **Minimum API Gate on `FileObserver`**: Both `AndroidFileObserverVaultWatcher` and `SyncEngineImpl.startVaultFileObserver` only start `FileObserver` when `Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q` (API 29), leaving API 26–28 (`minSdk = 26`) without filesystem watching.

---

## 4. Performance Bottlenecks

- **$O(N^2)$ Catalog Query During Full Reindex**: `SqlDelightIndexManager.indexNoteContent` (`shared/core-index/src/commonMain/kotlin/com/nool/core/index/SqlDelightIndexManager.kt`) calls `getNoteCatalog()` (which fetches all note titles, paths, and aliases from SQLite) on *every single note* indexed. During `rebuildIndex()` on a 10,000-note vault, this executes 10,000 full-table catalog queries and link-resolution scans (contributing to the 97.47 s full-reindex time noted in `docs/benchmarks.md`).
- **Full-Vault In-Memory Regex Scan in `getUnlinkedMentions`**: `SqlDelightIndexManager.getUnlinkedMentions` (`shared/core-index/src/commonMain/kotlin/com/nool/core/index/SqlDelightIndexManager.kt`) loads `getAllNotes().executeAsList()` (all note bodies) into memory and runs a `Regex` per title/alias across every note instead of pre-filtering with FTS5.
- **N+1 Query Pattern in `getBacklinks`**: `SqlDelightIndexManager.getBacklinks` queries `getBacklinksForNote` and then executes `getNote(link.sourcePath)` individually for each backlink.
- **Double File Read per Note in `FileManager.listItems`**: `FileManager.listItems` (`androidApp/src/main/java/com/nool/app/data/files/FileManager.kt`) reads the entire file via `entry.readText()` to parse frontmatter and then opens and reads the file a second time via `readFirstLines(entry, 140)` for every `.md` file in the folder, rather than querying the SQLite index or parsing the excerpt in one pass.
- **Nested `FileObserver` Coverage Gap**: `FileObserver(vaultDir, ...)` in `AndroidFileObserverVaultWatcher` and `SyncEngineImpl` only watches `vaultDir` itself, not subdirectories; edits inside nested folders are not observed unless triggered by in-app saves.

---

## 5. Missing Test Coverage

- **Zero Android Instrumented Tests**: `androidApp/src/androidTest` does not exist. There are no on-device/instrumented tests for Jetpack Compose UI screens, `GitSyncForegroundService`, `GitCloneForegroundService`, `GitSyncWorker`, `TaskReminderWorker`, `BiometricHelper`, `EncryptedSharedPreferences` behavior, or `MermaidRenderer` WebView rendering.
- **No `SyncEngineImpl` or `AndroidFileObserverVaultWatcher` Unit Tests**: `androidApp/src/test` has tests for Git models/clone/folder operations (`GitTest.kt`, `GitCloneResumableTest.kt`, `GitFolderAndTaskToggleTest.kt`) and `IndexMigrationHelperTest.kt`, but lacks unit tests for `SyncEngineImpl` conflict handling, retry loops, `activeConflicts` state transitions, and `AndroidFileObserverVaultWatcher`.
- **Unimplemented Roadmap Phases**: Per `docs/PROGRESS.md`, Phases 3–9 (Property Database Views, `core-git`/`core-sync` extraction, Desktop Client, Canvas, Interop/Publishing, Mobile Extras, On-device AI) remain unchecked.

*Concerns analysis: 2026-12-08*
