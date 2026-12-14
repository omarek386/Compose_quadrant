<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,55:396685,100:79ADAD&height=220&section=header&text=Compose%20Quadrant&fontSize=46&fontColor=FFFFFF&fontAlignY=38&desc=Jetpack%20Compose%202%C3%972%20Layout%20Showcase%20for%20Android&descAlignY=60&descSize=16&descColor=E6F2F2" alt="Compose Quadrant Header Banner" width="100%" />
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Kotlin-2.0.21-396685?style=for-the-badge&logo=kotlin&logoColor=79ADAD&labelColor=21384A" alt="Kotlin 2.0.21" />
  <img src="https://img.shields.io/badge/Jetpack_Compose-BOM_2024.09.00-396685?style=for-the-badge&logo=jetpackcompose&logoColor=79ADAD&labelColor=21384A" alt="Jetpack Compose BOM 2024.09.00" />
  <img src="https://img.shields.io/badge/Material_3-Compose-79ADAD?style=for-the-badge&logo=materialdesign&logoColor=FFFFFF&labelColor=21384A" alt="Material 3" />
  <img src="https://img.shields.io/badge/Android-API_24%E2%80%9336-396685?style=for-the-badge&logo=android&logoColor=79ADAD&labelColor=21384A" alt="Android API 24 to 36" />
  <img src="https://img.shields.io/badge/Gradle-8.13_(Kotlin_DSL)-396685?style=for-the-badge&logo=gradle&logoColor=79ADAD&labelColor=21384A" alt="Gradle 8.13 Kotlin DSL" />
  <img src="https://img.shields.io/badge/AGP-8.13.0-21384A?style=for-the-badge&logo=androidstudio&logoColor=79ADAD&labelColor=396685" alt="Android Gradle Plugin 8.13.0" />
</div>

<br />

## Overview

**Compose Quadrant** is a single-activity Android application built with **Kotlin** and **Jetpack Compose** that demonstrates weighted declarative layout composition by dividing the full screen into four equal-sized quadrants. Each quadrant highlights one foundational Jetpack Compose UI building block (`Text`, `Image`, `Row`, and `Column`) inside a reusable card composable.

---

## Implemented Features

- **Equal-Weight 2×2 Quadrant Grid** — Built in `Greeting()` (`MainActivity.kt`) using a full-size `Column` containing two equally weighted `Row` containers (`Modifier.weight(1f)`), each holding two equally weighted `TextCard` composables.
- **Reusable `TextCard` Composable** — Renders a full-size `Box` with a configurable background `Color`, `16.dp` padding, and a centered `Column` displaying a bold title (`16.dp` bottom spacing) and justified description text (`TextAlign.Justify`).
- **Edge-to-Edge Activity Host** — `MainActivity` extends `ComponentActivity`, enables edge-to-edge rendering via `enableEdgeToEdge()`, and wraps content in a Material 3 `Scaffold`.
- **Material 3 Theming** — `ComposeQuadrantTheme` configures light and dark color schemes (`Color.kt`), `Typography` (`Type.kt`), and automatic dynamic colors on Android 12+ (`API 31+`).
- **Compose Design Preview** — Includes a `@Preview(showBackground = true)` composable (`GreetingPreview`) for inspecting the layout in Android Studio.

### Quadrant Breakdown

| Position | Title | Description | Card Background |
| :--- | :--- | :--- | :---: |
| **Top-Left** | Text composable | Displays text and follows the recommended Material Design guidelines. | `#EADDFF` |
| **Top-Right** | Image composable | Creates a composable that lays out and draws a given Painter class object. | `#D0BCFF` |
| **Bottom-Left** | Row composable | A layout composable that places its children in a horizontal sequence. | `#B69DF8` |
| **Bottom-Right** | Column composable | A layout composable that places its children in a vertical sequence. | `#F6EDFF` |

---

## Tech Stack

| Layer | Technology / Library | Version |
| :--- | :--- | :--- |
| **Language** | Kotlin (JVM target 11) | `2.0.21` |
| **UI Toolkit** | Jetpack Compose (Compose BOM) | `2024.09.00` |
| **Design System** | Material 3 (`androidx.compose.material3`) | Managed by Compose BOM |
| **Compose Compiler** | `org.jetbrains.kotlin.plugin.compose` | `2.0.21` |
| **AndroidX Core & Activity** | `core-ktx` / `activity-compose` / `lifecycle-runtime-ktx` | `1.17.0` / `1.11.0` / `2.9.4` |
| **Android SDK** | `minSdk 24` · `compileSdk 36` · `targetSdk 36` | Android 7.0 – 16 |
| **Build System** | Gradle Wrapper (Kotlin DSL + Version Catalog) / AGP | `8.13` / `8.13.0` |
| **Testing** | JUnit 4 · AndroidX Test Ext JUnit · Espresso · Compose UI Test JUnit4 | `4.13.2` / `1.3.0` / `3.7.0` / BOM |

---

## Project Structure

```text
Compose_quadrant/
├── app/
│   ├── build.gradle.kts                          # Module config, SDK versions, Compose & dependencies
│   ├── proguard-rules.pro                        # ProGuard rules
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml               # App manifest & MainActivity launcher declaration
│       │   ├── java/com/example/composequadrant/
│       │   │   ├── MainActivity.kt               # MainActivity, Greeting, TextCard, GreetingPreview
│       │   │   └── ui/theme/
│       │   │       ├── Color.kt                  # Material 3 color palette definitions
│       │   │       ├── Theme.kt                  # ComposeQuadrantTheme (light/dark + dynamic color)
│       │   │       └── Type.kt                   # Material 3 Typography definitions
│       │   └── res/
│       │       ├── drawable/                     # Adaptive launcher foreground & background drawables
│       │       ├── mipmap-*/                     # Launcher icons across screen densities
│       │       ├── values/                       # colors.xml, strings.xml, themes.xml
│       │       └── xml/                          # backup_rules.xml, data_extraction_rules.xml
│       ├── test/java/com/example/composequadrant/
│       │   └── ExampleUnitTest.kt                # Local JVM unit test template
│       └── androidTest/java/com/example/composequadrant/
│           └── ExampleInstrumentedTest.kt        # Instrumented Android test template
├── gradle/
│   ├── libs.versions.toml                        # Gradle version catalog
│   └── wrapper/                                  # Gradle 8.13 wrapper properties & jar
├── build.gradle.kts                              # Top-level plugin declarations
├── gradle.properties                             # Gradle JVM, AndroidX, and Kotlin style settings
├── settings.gradle.kts                           # Root project name ("Compose quadrant") & :app module
├── gradlew                                       # Unix Gradle wrapper script
└── gradlew.bat                                   # Windows Gradle wrapper script
```

---

## Getting Started

### Prerequisites

- **Android Studio** supporting Android Gradle Plugin `8.13.0`
- **Android SDK Platform 36** (`compileSdk = 36`)
- **JDK 11** or higher (project targets JVM `11`)
- An **Android Emulator** or physical Android device running **Android 7.0 (API 24)** or higher

### 1. Clone the Repository

```bash
git clone https://github.com/omarek386/Compose_quadrant.git
cd Compose_quadrant
```

### 2. Run in Android Studio

1. Open the cloned `Compose_quadrant` folder in **Android Studio**.
2. Wait for **Gradle Sync** to download dependencies declared in `gradle/libs.versions.toml`.
3. Select an Android emulator or connected physical device (`API 24+`).
4. Click **Run (`app`)** to build and launch the application, or open `MainActivity.kt` in Split/Design view to inspect `GreetingPreview`.

### 3. Build & Test from the Command Line

> On macOS/Linux, ensure the Gradle wrapper script is executable first (`chmod +x gradlew`), or run `sh ./gradlew`. On Windows, use `gradlew.bat`.

```bash
# Make wrapper executable (macOS / Linux)
chmod +x gradlew

# Assemble the debug APK
./gradlew assembleDebug

# Install the debug APK on a connected device or running emulator
./gradlew installDebug

# Run local unit tests
./gradlew test

# Run instrumented tests on a connected device or emulator
./gradlew connectedAndroidTest
```

---

## Author

<div align="center">

### **Omar Khalifa**
**Mobile & Full-Stack Developer** · Alexandria, Egypt

<a href="https://omarkhalifa.me">
  <img src="https://img.shields.io/badge/Portfolio-omarkhalifa.me-396685?style=for-the-badge&logo=googlechrome&logoColor=79ADAD&labelColor=21384A" alt="Portfolio" />
</a>
<a href="https://linkedin.omarkhalifa.me">
  <img src="https://img.shields.io/badge/LinkedIn-Omar_Khalifa-396685?style=for-the-badge&logo=linkedin&logoColor=79ADAD&labelColor=21384A" alt="LinkedIn" />
</a>
<a href="mailto:omar@omarkhalifa.me">
  <img src="https://img.shields.io/badge/Email-omar%40omarkhalifa.me-79ADAD?style=for-the-badge&logo=gmail&logoColor=FFFFFF&labelColor=21384A" alt="Email" />
</a>

</div>

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,55:396685,100:79ADAD&height=110&section=footer" alt="Compose Quadrant Footer Banner" width="100%" />
</div>
