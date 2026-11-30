# PDF Forger

![PDF Forger Banner](docs/images/banner.jpg)

[![CI](https://github.com/Jassu78/PDF_Forger/actions/workflows/ci.yml/badge.svg)](https://github.com/Jassu78/PDF_Forger/actions/workflows/ci.yml)
![Android minSdk 29](https://img.shields.io/badge/Android-minSdk%2029%20%7C%20targetSdk%2034-3DDC84?logo=android&logoColor=white)
![Kotlin 2.1.0](https://img.shields.io/badge/Kotlin-2.1.0-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose%20(Material%203)-4285F4?logo=jetpackcompose&logoColor=white)
![100% Offline](https://img.shields.io/badge/Privacy-100%25%20Offline%20(No%20Network)-3FB950)
[![License](https://img.shields.io/badge/License-Apache%202.0-58A6FF.svg)](LICENSE)

An offline-first Android PDF toolkit built with **Kotlin**, **Jetpack Compose**, **Hilt**, **WorkManager**, **MuPDF (`fitz`)**, and **Apache POI**. All document processing runs locally on-device through Android's Storage Access Framework (SAF) with zero `<uses-permission>` declarations in [AndroidManifest.xml](app/src/main/AndroidManifest.xml).

---

## UI Overview

![PDF Forger UI Screens](UI%20screen.png)

> All seven tools from `HomeScreen` (`Image to PDF`, `Merge PDFs`, `Compress PDF`, `Convert PDF`, `Doc to PDF`, `Split PDF`, and `Reorder Pages`) share a dark Material 3 interface (`PdfForgeTheme`) and live progress view (`ProgressScreen`).

---

## Features & Engine Support

| Feature | Module | Engine & Implementation |
| :--- | :--- | :--- |
| **Image to PDF** | `:feature:pdf_creation` | Multi-image picker via Coil + `MuPdfImageToPdfTool` (centers & scales images onto A4 `595×842` pt pages, including HEIF/HEIC decoding) |
| **Merge PDFs** | `:feature:merge_split` | Combines multiple PDFs page-by-page using `PDFDocument.graftPage()` (`MuPdfMergeTool`) via `WorkManager` |
| **Split PDF** | `:feature:merge_split` | Extracts 1-based page ranges (`"1-5, 8, 10-12"`) into a new PDF (`MuPdfSplitTool`) via `WorkManager` |
| **Reorder / Rotate Pages** | `:feature:merge_split` | Per-page 90° rotation and page-order grafting (`MuPdfReorderTool`) via `WorkManager` |
| **Compress PDF** | `:feature:compression` | Re-writes streams with MuPDF `compress,compress-images,compress-fonts,garbage` and optional metadata scrubbing (`clean`) |
| **Convert PDF** | `:feature:conversion` | Exports PDF to **DOCX** (`XWPFDocument` + `StructuredTextWalker`), **Markdown** (`.md` + base64 PNGs), **Plain Text** (`.txt`), or **Images** (`.zip` of 2× PNGs). *PPTX export is marked as coming in a future update.* |
| **Doc to PDF** | `:feature:conversion` | Converts `.docx` files (`Apache POI`) to HTML, renders offscreen in Android `WebView` (JS & file access disabled), and slices into 150 DPI A4 pages with `PrintedPdfDocument` (`DocxToPdfTool`) |
| **Result Preview & Share** | `:common:ui` | Renders output PDFs using `android.graphics.pdf.PdfRenderer` and shares/opens output files via `FileProvider` |

---

## Architecture

![PDF Forger 15-Module Clean Architecture](docs/images/architecture.svg)

The Gradle build in [settings.gradle.kts](settings.gradle.kts) organizes the project into **15 modules**:

```text
PDF_Forger/
├── app/                     # PdfForgeApp (@HiltAndroidApp + WorkManager), MainActivity, NavHost
├── domain/
│   ├── models/              # PdfDocument, OperationResult, OperationPayload, ErrorCode
│   └── core/                # PdfTool interfaces, validation rules, 8 Use Cases + unit tests
├── data/
│   ├── impl/                # SafFileAdapter (SAF metadata & stream access), Hilt DataModule
│   ├── storage/             # TempFileManager (cacheDir/pdf_forge_temp & filesDir/output)
│   └── worker/              # PdfWorker (@HiltWorker CoroutineWorker) & WorkManagerHelper
├── engine/
│   ├── mupdf/               # com.artifex.mupdf:fitz:1.27.1 + Apache POI PDF/export tools
│   └── converter/           # DocxToPdfTool (Apache POI + offscreen WebView + PrintedPdfDocument)
├── common/
│   ├── ui/                  # PdfForgeTheme, Screen routes, ProgressScreen, PdfResultScreen, DocumentResultScreen
│   └── utils/               # Shared utility module
└── feature/
    ├── home/                # HomeScreen & HomeViewModel (2-column tool grid)
    ├── pdf_creation/        # ImageToPdfScreen & ImageToPdfViewModel
    ├── merge_split/         # MergePdfScreen, SplitPdfScreen, ReorderPagesScreen
    ├── compression/         # CompressionScreen & CompressionViewModel
    └── conversion/          # ConversionScreen & DocumentToPdfScreen
```

---

## Tech Stack & Requirements

| Component | Version / Detail | Source |
| :--- | :--- | :--- |
| **Android SDK** | `minSdk 29` (Android 10) • `compileSdk 34` • `targetSdk 34` | [app/build.gradle.kts](app/build.gradle.kts) |
| **Language / JVM** | Kotlin `2.1.0` • Java `17` | [gradle/libs.versions.toml](gradle/libs.versions.toml) |
| **Build System** | AGP `8.4.0` • Gradle `8.6` | [gradle-wrapper.properties](gradle/wrapper/gradle-wrapper.properties) |
| **UI & Navigation** | Jetpack Compose BOM `2024.08.00` • Material 3 • Navigation `2.8.0` | [gradle/libs.versions.toml](gradle/libs.versions.toml) |
| **DI & Async** | Hilt `2.58` • WorkManager `2.9.0` • Coroutines `1.8.0` | [gradle/libs.versions.toml](gradle/libs.versions.toml) |
| **PDF & Office Engines** | MuPDF `com.artifex.mupdf:fitz:1.27.1` (`maven.ghostscript.com`) • Apache POI `5.2.5` • `pdfbox-android:2.0.27.0` | [engine/mupdf/build.gradle.kts](engine/mupdf/build.gradle.kts) |
| **Testing & Lint** | JUnit 5 `5.10.1` • MockK `1.13.9` • Detekt `1.23.4` | [gradle/libs.versions.toml](gradle/libs.versions.toml) |

---

## Build & Run

### 1. Clone the repository

```bash
git clone https://github.com/Jassu78/PDF_Forger.git
cd PDF_Forger
```

### 2. Build APK / AAB

```bash
# Build debug APK
./gradlew assembleDebug

# Build release App Bundle (uses RELEASE_KEYSTORE_* env vars if set, otherwise debug signing)
./gradlew bundleRelease
```

### 3. Run unit tests

```bash
./gradlew testDebugUnitTest
```

> **MuPDF dependency:** `com.artifex.mupdf:fitz:1.27.1` is fetched directly from `https://maven.ghostscript.com` configured in [settings.gradle.kts](settings.gradle.kts) — no local NDK or CMake setup is required. See [MUPDF_INTEGRATION.md](engine/mupdf/MUPDF_INTEGRATION.md) for details.

---

## CI / CD Workflows

| Workflow | Trigger | Actions |
| :--- | :--- | :--- |
| **[ci.yml](.github/workflows/ci.yml)** | Push / PR to `main` or `master` | Android lint, unit tests, and debug APK build artifact |
| **[release.yml](.github/workflows/release.yml)** | Tag push (`v*`) | Builds release AAB & APK and publishes a GitHub Release |
| **[pages.yml](.github/workflows/pages.yml)** | Push to `main` or `master` | Optional GitHub Actions site workflow (see [.github/WORKFLOWS.md](.github/WORKFLOWS.md)) |

---

## License

This project is licensed under the **Apache License 2.0** — see [LICENSE](LICENSE).  
Third-party component attributions and licenses (including **MuPDF** under **AGPL v3**, Apache POI, and PDFBox) are listed in [NOTICE](NOTICE).
