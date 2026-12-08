---
last_mapped_commit: 79d849683d0cf966b5bae4d0e50db7acb41fa844
last_mapped_at: 2026-12-08
---
# External Integrations & Data Storage

**Analysis Date:** 2026-12-08

## External Services & Network

Nool is an offline-first application with no proprietary backend API; network access (`INTERNET`, `ACCESS_NETWORK_STATE` in `androidApp/src/main/AndroidManifest.xml`) is used for user-configured Git remotes.

- **Git Remote Sync (HTTPS & SSH)**:
  - Implemented via Eclipse JGit (`6.8.0.202311291450-r`) and `com.github.mwiede:jsch` (`0.2.17`) in `androidApp/src/main/java/com/nool/app/data/git/GitRepositoryImpl.kt`
  - Explicitly registers `org.eclipse.jgit.transport.http.JDKHttpConnectionFactory` for HTTPS transport and `SshSessionFactoryImpl` (`androidApp/src/main/java/com/nool/app/data/git/SshSessionFactoryImpl.kt`) for SSH transport
  - Supports clone, fetch, pull, commit, push, branch listing, status, diff, history, and frontmatter merge conflict resolution (`androidApp/src/main/java/com/nool/app/data/git/FrontmatterMerger.kt`)
- **Network Connectivity Monitoring**:
  - `NetworkMonitor` (`androidApp/src/main/java/com/nool/app/sync/NetworkMonitor.kt`) uses Android `ConnectivityManager.NetworkCallback` with `NET_CAPABILITY_INTERNET` and `TRANSPORT_WIFI` checks to expose `StateFlow<NetworkState>` for sync gating

## Databases & Indexing

- **SQLDelight + SQLite FTS5**:
  - Database name on Android: `nool_index_v5.db` via `AndroidSqliteDriver` (`androidApp/src/main/java/com/nool/app/di/AppModule.kt`)
  - Schema & queries defined in `shared/core-index/src/commonMain/sqldelight/com/nool/core/index/db/NoolIndex.sq` (`NoolDatabase` in package `com.nool.core.index.db`)
  - Tables: `notes`, `links`, `calendar_events`, and FTS5 virtual table `note_fts` (`content='notes'`, `prefix='2 3'`, `tokenize='unicode61'`) kept in sync via `notes_ai`, `notes_ad`, and `notes_au` triggers
  - Self-healing `AndroidSqliteDriver.Callback.onOpen` in `androidApp/src/main/java/com/nool/app/di/AppModule.kt` ensures tables, indices, FTS5 virtual table, and triggers exist
  - Shared KMP index logic in `shared/core-index/src/commonMain/kotlin/com/nool/core/index/SqlDelightIndexManager.kt` wrapped on Android by `androidApp/src/main/java/com/nool/app/data/index/IndexManager.kt`
- **Legacy Room Migration**:
  - `IndexMigrationHelper` (`androidApp/src/main/java/com/nool/app/data/index/IndexMigrationHelper.kt`) detects legacy `nool_index_cache.db`, re-indexes markdown files into SQLDelight, and deletes the old Room database and `-wal`/`-shm` files upon completion

## Authentication & Credentials

- **Encrypted Credential Storage**:
  - `GitCredentialsStore` (`androidApp/src/main/java/com/nool/app/data/git/GitCredentialsStore.kt`) stores HTTPS tokens/usernames, SSH private/public keys, passphrases, author identity, remote URL/name, repo subfolder, and clone job state in `EncryptedSharedPreferences` (`nool_git_secure_prefs`) backed by `MasterKey.KeyScheme.AES256_GCM` (`AES256_SIV` keys, `AES256_GCM` values), with fallback to `nool_git_fallback_prefs`
- **SSH Key Management & TOFU**:
  - Generates 256-bit Ed25519 keypairs via JSch (`KeyPair.ED25519`) in `GitCredentialsStore.generateEd25519Keypair`
  - Trust On First Use (TOFU) host key verification persisted in `<filesDir>/git_known_hosts` and enforced by `SshSessionFactoryImpl` (`StrictHostKeyChecking` set to `"ask"` when empty, `"yes"` otherwise)
- **Biometric App Lock**:
  - `BiometricHelper` (`androidApp/src/main/java/com/nool/app/security/BiometricHelper.kt`) uses `androidx.biometric.BiometricManager` and `BiometricPrompt` with `BIOMETRIC_STRONG or DEVICE_CREDENTIAL` authenticators and a `30_000L` ms background lock timeout

## Local Storage & File System

- **Markdown Vault (Source of Truth)**:
  - `FileManager` (`androidApp/src/main/java/com/nool/app/data/files/FileManager.kt`) stores plain `.md` files under `<filesDir>/vault`, soft-deleted items under `.trash` (with `manifest.json`), and media under `attachments/`
  - Path traversal protection in `FileManager.resolveSafe` verifies canonical paths stay within `vaultRoot`
- **File System Watchers**:
  - `AndroidFileObserverVaultWatcher` (`androidApp/src/main/java/com/nool/app/data/index/AndroidFileObserverVaultWatcher.kt`) uses Android `FileObserver` (API 29+) for `.md` change/delete events; `SyncEngineImpl` (`androidApp/src/main/java/com/nool/app/sync/SyncEngineImpl.kt`) debounces file changes (`2000L` ms) to trigger auto-sync
- **User Preferences**:
  - `SettingsRepository` (`androidApp/src/main/java/com/nool/app/settings/SettingsRepository.kt`) uses Jetpack DataStore Preferences (`nool_settings`)
- **Exports & File Sharing**:
  - `PdfExporter` (`androidApp/src/main/java/com/nool/app/data/export/PdfExporter.kt`) writes A4 PDFs via `android.graphics.pdf.PdfDocument` to `<cacheDir>/exports`
  - `androidx.core.content.FileProvider` (`${applicationId}.fileprovider`, `@xml/file_paths` in `androidApp/src/main/AndroidManifest.xml`) shares exported files
  - `MainActivity` (`androidApp/src/main/AndroidManifest.xml`) accepts `ACTION_SEND` (`text/plain`, `image/*`) and `ACTION_SEND_MULTIPLE` (`image/*`) share intents
- **Audio & WebView Assets**:
  - `AudioRecorderManager` (`androidApp/src/main/java/com/nool/app/ui/editor/audio/AudioRecorderManager.kt`) records `.m4a` (MPEG-4 / AAC) using `android.media.MediaRecorder` (`RECORD_AUDIO` permission)
  - `MermaidRenderer` (`androidApp/src/main/java/com/nool/app/ui/editor/mermaid/MermaidRenderer.kt`) renders diagrams offline using `android.webkit.WebView` and bundled `androidApp/src/main/assets/mermaid/mermaid_runner.html` + `mermaid.min.js`

## Background Workers & Services

- **WorkManager (`CoroutineWorker`)**:
  - `GitSyncWorker` (`androidApp/src/main/java/com/nool/app/sync/GitSyncWorker.kt`): Periodic background Git sync fallback invoking `SyncEngine.triggerSyncNow()`
  - `TaskReminderWorker` & `TaskReminderScheduler` (`androidApp/src/main/java/com/nool/app/tasks/TaskReminderWorker.kt`, `TaskReminderScheduler.kt`): Periodic 6-hour (`nool_task_reminder_work`) check for due/overdue tasks, posting notifications on channel `nool_task_reminders`
  - `CalendarReminderWorker` & `CalendarReminderScheduler` (`androidApp/src/main/java/com/nool/app/ui/calendar/CalendarReminderScheduler.kt`): Unique one-time work (`calendar_event_reminder_<eventId>`) posting notifications on channel `nool_calendar_reminders`
- **Foreground Services (`foregroundServiceType="dataSync"`)**:
  - `GitSyncForegroundService` (`androidApp/src/main/java/com/nool/app/sync/GitSyncForegroundService.kt`): Persistent sync service on channel `nool_git_sync_channel`
  - `GitCloneForegroundService` (`androidApp/src/main/java/com/nool/app/sync/GitCloneForegroundService.kt`): Resumable long-running clone service on channel `nool_git_clone_channel` using `PowerManager.WakeLock` (`WAKE_LOCK` permission)

---
*Integrations analysis: 2026-12-08*
