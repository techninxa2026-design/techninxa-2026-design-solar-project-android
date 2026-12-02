# IDCOLDA Android — Tide Flow Motion

Native Flutter application source for the existing IDCOLDA ASP.NET Core MVC backend. API: https://idcolda.com/api/v1. Existing Android application ID: com.techninxa.idcolda_ms. No separate database or backend.

## Windows build

Install Flutter 3.47 or later, your existing JDK 25 and Android Studio SDK. Run flutter doctor -v and flutter doctor --android-licenses. From the repository root:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\setup-android.ps1 -BuildDebug
```

Linux: bash setup-android.sh --build-debug. Setup restores only missing Gradle wrapper files from a temporary Flutter scaffold; it preserves the existing runner and package identity. It resolves dependencies, formats sources, runs static analysis and tests, and builds a debug APK when requested. After success: build/app/outputs/flutter-apk/app-debug.apk. Use flutter run with a connected device. The Flutter package name is idcolda; Android application ID remains com.techninxa.idcolda_ms.

## Java 25 compatibility

The Android toolchain restores the original Flutter 3.47 template: Gradle 9.3.1, AGP 9.1.0 and Kotlin 2.4.0. The Gradle JVM may use Java 25; Android source/target bytecode remains Java 17. The template's legacy DSL/Kotlin flags retain compatibility with existing Flutter plugins. No JDK installation or global Flutter JDK setting is required. CI uses Flutter 3.47.0 and Java 25. The new configuration must pass CI and local builds before release.

## Android API 36 and file selection

Flutter 3.47 defaults to Android compile SDK 36. file_picker 8.3.7 hardcodes API 34 and fails AAR metadata checks against the updated lifecycle library. file_picker 11.0.3 uses Flutter's compile SDK, includes upstream path-traversal and MIME fixes, and retains the older secure-storage stack's compatible Win32 dependency. The Dart picker calls use the v11 static methods. A scoped Gradle workaround explicitly applies Kotlin only to file_picker when AGP 9 is running with android.builtInKotlin=false (upstream issue #2200). Do not edit the Pub cache, disable AAR validation, or change the Android minSdk/targetSdk to solve this compile-only mismatch. Keep Android SDK Platform 36 installed. This combination needs CI/device verification.

## Architecture

- lib/api.dart: HTTPS transport, rotating JWT sessions, secure storage, workspace tickets, JSON/form/multipart requests; no automatic write replay.
- lib/main.dart: animated splash, branded authentication, invitation flow, workspace selection, role-aware navigation, dashboard.
- lib/theme.dart: ocean-blue Tide Flow theme, curved backgrounds, animated solar illustration, company colors, Night mode.
- lib/catalog.dart and assets/routes.json: 151 route definitions and access-aware module metadata.
- lib/operations.dart: live operational lists, details, forms, uploads, hierarchy, inventory, client records, installation and sales.
- lib/copy.dart: partial Bengali localization.
- test/api_test.dart: mocked HTTP/route contract tests, not production requests.
- docs/api_parity_audit.md: MVC route audit and design mapping.

## Verification and safety

Backend baseline 08e53d4fc91a87abe4a12bd07a6d71bc8eb8f319; MVC draft PR #54 adds optional installer verification metadata, not deployed. The intended production API is https://idcolda.com/api/v1; the MVC server must enable MobileApi:Enabled and supply a persistent 32+ byte MobileApi:SigningKeyBase64. Public /api requests otherwise return HTTP 503. Ensure the Cloudflare tunnel for idcolda.com reaches the running MVC app; domain changes alone do not turn on the mobile API. Existing MVC authentication, SQL-backed company permissions and the 151 route catalog remain unchanged. The app does not contain server signing keys, passwords or database credentials. The server is the authority for all company access and permissions. Production mutations require explicit confirmation. Never use real customer records for destructive testing.

This is a source implementation candidate. Do not publish until GitHub Actions analyzer, unit tests and debug APK build pass, then test on real devices with designated accounts and test records. Route catalog completeness does not establish end-to-end feature parity. Full visual parity with every approved preview frame, Bengali copy, invitation App Links, installer SMS verification and release signing remain acceptance work. No inverter telemetry exists in the audited MVC baseline. Production SQL integration certification is not complete. Use the separate MVC repository for backend changes.
