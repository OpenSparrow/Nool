---
last_mapped_commit: 79d849683d0cf966b5bae4d0e50db7acb41fa844
last_mapped_at: 2026-12-08
---
# Technology Stack

**Analysis Date:** 2026-12-08

## Languages & Runtime

- **Kotlin**: `2.0.21` (`gradle/libs.versions.toml`), configured with `kotlin.code.style=official` (`gradle.properties`)
- **Java / JVM Target**: Java 17 (`JavaVersion.VERSION_17` / `JvmTarget.JVM_17`) across `androidApp/build.gradle.kts` and `build-logic/src/main/kotlin/nool.kmp.library.gradle.kts`
- **Core Library Desugaring**: `com.android.tools:desugar_jdk_libs:2.1.3` enabled in `androidApp/build.gradle.kts`
- **SQL (SQLite / FTS5)**: SQLDelight `.sq` schema and queries in `shared/core-index/src/commonMain/sqldelight/com/nool/core/index/db/NoolIndex.sq`
- **JavaScript / HTML (Bundled Assets)**: `androidApp/src/main/assets/mermaid/mermaid.min.js` and `androidApp/src/main/assets/mermaid/mermaid_runner.html` for local Mermaid diagram rendering

## Build System & Project Structure

- **Gradle**: `8.10.2` (`gradle/wrapper/gradle-wrapper.properties`) with `-Xmx2048m -Dfile.encoding=UTF-8` (`gradle.properties`)
- **Android Gradle Plugin (AGP)**: `8.7.2` (`gradle/libs.versions.toml`)
- **Version Catalog**: `gradle/libs.versions.toml`
- **Convention Plugins (`build-logic/`)**:
  - `build-logic/build.gradle.kts` (`kotlin-dsl`, depends on AGP, Kotlin Gradle Plugin, and SQLDelight Gradle Plugin)
  - `build-logic/src/main/kotlin/nool.kmp.library.gradle.kts` (`nool.kmp.library` convention plugin configuring `org.jetbrains.kotlin.multiplatform` with `androidTarget` + `jvm`, `com.android.library` with `compileSdk = 35`, `minSdk = 26`, JVM 17, `kotlinx-coroutines-core`, `kotlin("test")`, `kotlinx-coroutines-test`, and `junit`)
- **Modules (`settings.gradle.kts`)**:
  - `:androidApp` — Android application (`com.nool.app`, `minSdk = 26`, `targetSdk = 35`, `compileSdk = 35`, `versionCode = 1`, `versionName = "0.1.0"`, ABI splits for `arm64-v8a`, `armeabi-v7a`, and universal APK)
  - `:shared:core-model` — KMP shared domain models (`com.nool.core.model`, `shared/core-model/build.gradle.kts`)
  - `:shared:core-markdown` — KMP Markdown/task/wiki-link/flashcard/callout/syntax parsers (`com.nool.core.markdown`, `shared/core-markdown/build.gradle.kts`)
  - `:shared:core-graph` — KMP graph layout engine (`com.nool.core.graph`, `shared/core-graph/build.gradle.kts`)
  - `:shared:core-templates` — KMP template engine (`com.nool.core.templates`, `shared/core-templates/build.gradle.kts`)
  - `:shared:core-index` — KMP SQLDelight index database, FTS5 search, link resolver, and vault watcher (`com.nool.core.index`, `shared/core-index/build.gradle.kts`)
- **CI/CD**:
  - GitHub Actions: `.github/workflows/release.yml` (JDK 17 Temurin, runs `./gradlew testDebugUnitTest --no-daemon` and `./gradlew assembleRelease --no-daemon`, publishes APKs via `softprops/action-gh-release@v2` and `actions/upload-artifact@v4`)
  - GitLab CI: `.gitlab-ci.yml` (`eclipse-temurin:17-jdk`, stages `test`, `build`, `release`)

## Frameworks & Libraries

### UI & AndroidX (`androidApp/build.gradle.kts`, `gradle/libs.versions.toml`)

- **Jetpack Compose**: Compose BOM `2024.10.01` with `kotlin.plugin.compose` (`2.0.21`)
  - `androidx.compose.ui`, `androidx.compose.ui-graphics`, `androidx.compose.ui-tooling-preview`, `androidx.compose.material3`
  - `androidx.compose.material:material-icons-extended:1.7.5`
  - Debug: `androidx.compose.ui-tooling`, `androidx.compose.ui-test-manifest`
- **AndroidX Core & Lifecycle**:
  - `androidx.core:core-ktx:1.15.0`
  - `androidx.lifecycle:lifecycle-runtime-ktx:2.8.7`
  - `androidx.lifecycle:lifecycle-viewmodel-compose:2.8.7`
  - `androidx.activity:activity-compose:1.9.3`
  - `androidx.navigation:navigation-compose:2.8.3`
- **Image Loading**: `io.coil-kt:coil-compose:2.7.0`
- **Home Screen Widget**: `AppWidgetProvider` (`androidApp/src/main/java/com/nool/app/widget/QuickNoteWidgetProvider.kt`)

### Dependency Injection & Concurrency

- **Koin**: `3.5.6` (`koin-core`, `koin-android`, `koin-androidx-compose`) wired in `androidApp/src/main/java/com/nool/app/NoolApplication.kt` and `androidApp/src/main/java/com/nool/app/di/AppModule.kt`
- **Kotlinx Coroutines**: `1.9.0` (`kotlinx-coroutines-core`, `kotlinx-coroutines-android`)
- **Kotlinx DateTime**: `0.6.1` (`kotlinx-datetime`, exposed as `api` in `shared/core-templates/build.gradle.kts` and used in `androidApp/build.gradle.kts`)

### Persistence, Search & Preferences

- **SQLDelight**: `2.0.2` (`app.cash.sqldelight` plugin in `shared/core-index/build.gradle.kts`)
  - `android-driver` (`androidMain` in `shared/core-index/build.gradle.kts`)
  - `sqlite-driver` (`jvmMain` in `shared/core-index/build.gradle.kts` and `testImplementation` in `androidApp/build.gradle.kts`)
  - `primitive-adapters`, `coroutines-extensions` (`commonMain` in `shared/core-index/build.gradle.kts`)
- **DataStore Preferences**: `androidx.datastore:datastore-preferences:1.1.1` (`androidApp/src/main/java/com/nool/app/settings/SettingsRepository.kt`)
- **Room (Catalog Only)**: Defined in `gradle/libs.versions.toml` (`room = "2.6.1"`, `ksp = "2.0.21-1.0.28"`), not applied in `androidApp/build.gradle.kts`; legacy Room DB cleanup handled by `androidApp/src/main/java/com/nool/app/data/index/IndexMigrationHelper.kt`

### Markdown, Git & Security

- **CommonMark**: `0.22.0` (`commonmark`, `commonmark-ext-gfm-tables`, `commonmark-ext-gfm-strikethrough`) used in `shared/core-markdown/build.gradle.kts` and `androidApp/build.gradle.kts`
- **Eclipse JGit**: `6.8.0.202311291450-r` (`org.eclipse.jgit`, `org.eclipse.jgit.ssh.jsch`), excluding `org.apache.httpcomponents` and `com.jcraft:jsch`
- **JSch (mwiede fork)**: `com.github.mwiede:jsch:0.2.17`
- **Security & Biometrics**:
  - `androidx.security:security-crypto:1.1.0-alpha06` (`EncryptedSharedPreferences`, `MasterKey`)
  - `androidx.biometric:biometric:1.2.0-alpha05`

### Background Processing & Testing

- **WorkManager**: `androidx.work:work-runtime-ktx:2.9.1`
- **Testing**:
  - `junit:junit:4.13.2`, `kotlin("test")`, `kotlinx-coroutines-test:1.9.0`
  - `app.cash.sqldelight:sqlite-driver:2.0.2` (JVM unit tests)
  - `org.json:json:20240303` (`testImplementation` in `androidApp/build.gradle.kts`)
  - `androidx.test.ext:junit:1.2.1`, `androidx.test.espresso:espresso-core:3.6.1` (`androidTestImplementation`)

## Configuration & Build Variants

- **Build Types (`androidApp/build.gradle.kts`)**:
  - `debug`: `isMinifyEnabled = false`, `applicationIdSuffix = ".debug"`; `NoolApplication` enables `StrictMode` thread/VM policies when `BuildConfig.DEBUG` is true
  - `release`: `isMinifyEnabled = true`, `isShrinkResources = true`, ProGuard rules in `androidApp/proguard-rules.pro`
- **Signing**: Reads `KEYSTORE_FILE`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` environment variables with fallback to `~/.android/debug.keystore` (`androidApp/build.gradle.kts`)
- **Packaging Exclusions**: `/META-INF/{AL2.0,LGPL2.1}`, `/META-INF/INDEX.LIST`, `/META-INF/DEPENDENCIES` (`androidApp/build.gradle.kts`)

---
*Tech stack analysis: 2026-12-08*
