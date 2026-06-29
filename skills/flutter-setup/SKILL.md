---
name: flutter-setup
description: Use once after a new Flutter project is confirmed in brainstorming. Sets up a production-ready project from scratch — git, CI/CD, code quality, testing, docs, legal.
---

# Flutter Project Setup

One-time skill. Turns a blank directory into a production-ready Flutter project that needs no cleanup.

<HARD-GATE>
Only invoke this for NEW projects. Do not invoke for existing projects that already have a pubspec.yaml.
</HARD-GATE>

## Step 0: Research Current Tools

Before generating any files, dispatch a Sonnet research agent using `skills/shared/flutter-research-agent.md` with:

```json
{
  "packages": [
    "very_good_analysis", "flutter_riverpod", "riverpod_annotation",
    "riverpod_generator", "go_router", "freezed", "freezed_annotation",
    "json_annotation", "json_serializable", "build_runner", "dio",
    "logger", "envied", "envied_generator", "mocktail",
    "flutter_launcher_icons", "flutter_native_splash", "flutter_lints"
  ]
}
```

Store the research output. All version pins in generated files use these versions — never use training-data versions.

Then dispatch an Opus agent (`model: opus`) to decide which optional packages apply given the project type confirmed in brainstorming.

## Step 1: Flutter Create + Git Init

```bash
flutter create . --org com.[company] --project-name [project_name] --platforms android,ios
git init
```

Replace the generated `.gitignore` with:

```
# Flutter / Dart
.dart_tool/
.flutter-plugins
.flutter-plugins-dependencies
build/
*.g.dart
*.freezed.dart
*.mocks.dart

# IDE
.idea/
.vscode/
*.iml

# Android
android/local.properties
android/.gradle/
android/key.properties
*.keystore
*.jks

# iOS
ios/Pods/
ios/.symlinks/
ios/Flutter/Flutter.framework
ios/Flutter/Flutter.podspec
GoogleService-Info.plist

# Env / Secrets
.env
.env.*
!.env.example
google-services.json

# Generated
coverage/
```

Create `.gitattributes`:
```
* text=auto
*.dart text eol=lf
*.yaml text eol=lf
```

## Step 2: Code Quality — analysis_options.yaml

Replace `analysis_options.yaml`:

```yaml
include: package:very_good_analysis/analysis_options.yaml

analyzer:
  errors:
    missing_required_param: error
    missing_return: error
  exclude:
    - "**/*.g.dart"
    - "**/*.freezed.dart"

linter:
  rules:
    avoid_print: true
    prefer_const_constructors: true
    prefer_const_declarations: true
```

Add `very_good_analysis: [version from Step 0 research]` to `dev_dependencies` in `pubspec.yaml`.

## Step 3: Project Structure

```bash
mkdir -p lib/app/router lib/app/theme lib/app/providers
mkdir -p lib/features
mkdir -p lib/shared/widgets lib/shared/utils lib/shared/constants
mkdir -p test/helpers integration_test
```

Create `lib/app/router/app_router.dart`:
```dart
import 'package:go_router/go_router.dart';
import 'package:riverpod_annotation/riverpod_annotation.dart';

part 'app_router.g.dart';

@riverpod
GoRouter appRouter(AppRouterRef ref) {
  return GoRouter(
    initialLocation: '/',
    routes: const [],
  );
}
```

Create `lib/app/theme/app_theme.dart`:
```dart
import 'package:flutter/material.dart';

class AppTheme {
  const AppTheme._();

  static ThemeData light() => ThemeData(
    useMaterial3: true,
    colorScheme: ColorScheme.fromSeed(seedColor: Colors.blue),
  );

  static ThemeData dark() => ThemeData(
    useMaterial3: true,
    colorScheme: ColorScheme.fromSeed(
      seedColor: Colors.blue,
      brightness: Brightness.dark,
    ),
  );
}
```

Create `lib/shared/constants/app_constants.dart`:
```dart
abstract final class AppConstants {
  // Add app-wide constants here
}
```

Update `lib/main.dart`:
```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'app/router/app_router.dart';
import 'app/theme/app_theme.dart';

void main() {
  runApp(const ProviderScope(child: App()));
}

class App extends ConsumerWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final router = ref.watch(appRouterProvider);
    return MaterialApp.router(
      title: '[App Name]',
      theme: AppTheme.light(),
      darkTheme: AppTheme.dark(),
      routerConfig: router,
    );
  }
}
```

## Step 4: pubspec.yaml

Write final `pubspec.yaml` using versions from Step 0 research output:

```yaml
name: [project_name]
description: [one-line description from brainstorming]
version: 1.0.0+1
publish_to: none

environment:
  sdk: '[Dart SDK constraint — confirm from flutter-research-agent output]'
  flutter: '[Flutter SDK minimum — confirm from flutter-research-agent output]'

dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: [version from research]
  riverpod_annotation: [version from research]
  go_router: [version from research]
  freezed_annotation: [version from research]
  json_annotation: [version from research]
  dio: [version from research]
  logger: [version from research]
  envied: [version from research]

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: [version from research]
  very_good_analysis: [version from research]
  riverpod_generator: [version from research]
  build_runner: [version from research]
  freezed: [version from research]
  json_serializable: [version from research]
  envied_generator: [version from research]
  mocktail: [version from research]
  flutter_launcher_icons: [version from research]
  flutter_native_splash: [version from research]

flutter_launcher_icons:
  android: true
  ios: true
  image_path: "assets/icons/app_icon.png"

flutter_native_splash:
  color: "#FFFFFF"
  color_dark: "#000000"
```

## Step 5: CI/CD — GitHub Actions

Create `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  pull_request:
    branches: [main, dev]
  push:
    branches: [main, dev]

jobs:
  analyze-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4  # verify: https://github.com/actions/checkout/releases
      - uses: subosito/flutter-action@v2  # verify: https://github.com/subosito/flutter-action/releases
        with:
          channel: stable
          cache: true
      - run: flutter pub get
      - run: dart format --set-exit-if-changed .
      - name: Generate code
        run: dart run build_runner build --delete-conflicting-outputs
      - run: flutter analyze --fatal-infos
      - run: flutter test --coverage
      - uses: codecov/codecov-action@v4  # verify: https://github.com/codecov/codecov-action/releases
        with:
          files: coverage/lcov.info
```

Create `.github/workflows/release.yml`:

```yaml
name: Release

on:
  push:
    tags:
      - 'v*'

jobs:
  build-android:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4  # verify: https://github.com/actions/checkout/releases
      - uses: subosito/flutter-action@v2  # verify: https://github.com/subosito/flutter-action/releases
        with:
          channel: stable
          cache: true
      - run: flutter pub get
      - name: Generate code
        run: dart run build_runner build --delete-conflicting-outputs
      - run: flutter build apk --release
      - name: Upload APK artifact
        uses: actions/upload-artifact@v4  # verify: https://github.com/actions/upload-artifact/releases
        with:
          name: release-apk
          path: build/app/outputs/flutter-apk/app-release.apk

  create-release:
    needs: [build-android]
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4  # verify: https://github.com/actions/checkout/releases
      - name: Download APK artifact
        uses: actions/download-artifact@v4  # verify: https://github.com/actions/download-artifact/releases
        with:
          name: release-apk
          path: artifacts/
      - uses: softprops/action-gh-release@v2  # verify: https://github.com/softprops/action-gh-release/releases
        with:
          generate_release_notes: true
          files: artifacts/app-release.apk
```

Create `.github/pull_request_template.md`:

```markdown
## What does this PR do?

## How to test

## Checklist
- [ ] `flutter analyze` passes with zero warnings
- [ ] `flutter test` passes
- [ ] New code has tests
```

Create `.github/ISSUE_TEMPLATE/bug_report.md`:

```markdown
---
name: Bug report
about: Report a bug
---

**Describe the bug**

**Steps to reproduce**

**Expected behaviour**

**Device / OS version**
```

Create `.github/ISSUE_TEMPLATE/feature_request.md`:

```markdown
---
name: Feature request
about: Suggest a feature
---

**Problem this solves**

**Proposed solution**
```

## Step 6: Testing Foundation

Create `test/helpers/test_helpers.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

Widget buildTestWidget(Widget child, {List<Override> overrides = const []}) {
  return ProviderScope(
    overrides: overrides,
    child: MaterialApp(home: child),
  );
}
```

Create `test/helpers/mocks.dart`:
```dart
// Add mock declarations here as features are added.
// Example:
// class MockAuthRepository extends Mock implements AuthRepository {}
```

Create `integration_test/app_test.dart`:
```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';
import 'package:[project_name]/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  testWidgets('app starts without crash', (tester) async {
    app.main();
    await tester.pumpAndSettle();
  });
}
```

## Step 7: Security

Create `android/app/proguard-rules.pro`:
```
# Flutter
-keep class io.flutter.** { *; }
-keep class io.flutter.plugins.** { *; }

# Add project-specific rules below
```

Create `android/key.properties.example`:
```
storePassword=
keyPassword=
keyAlias=
storeFile=
```

Create `.env.example`:
```
# Copy to .env and fill values — never commit .env
API_BASE_URL=
```

Create `lib/shared/constants/env.dart`:
```dart
import 'package:envied/envied.dart';

part 'env.g.dart';

@Envied(path: '.env')
abstract class Env {
  @EnviedField(varName: 'API_BASE_URL')
  static const String apiBaseUrl = _Env.apiBaseUrl;
}
```

## Step 8: Dependency Hygiene

Create `.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: pub
    directory: /
    schedule:
      interval: weekly
      day: monday
    open-pull-requests-limit: 5
    labels:
      - dependencies
```

## Step 9: Release Pipeline Assets

```bash
mkdir -p assets/icons
```

Add placeholder note in `assets/icons/README.md`:
```
Replace app_icon.png with a 1024×1024 PNG before the first release.
flutter_launcher_icons will generate all required sizes from it.
```

## Step 10: Observability

Create `lib/shared/utils/logger.dart`:
```dart
import 'package:logger/logger.dart';

final appLogger = Logger(
  printer: PrettyPrinter(
    methodCount: 0,
    errorMethodCount: 8,
    lineLength: 80,
    colors: true,
    printEmojis: false,
  ),
  level: Level.debug,
);
```

Create `docs/observability.md`:
```markdown
# Observability

## Current Setup
- Structured logging via `logger` package (`lib/shared/utils/logger.dart`)
- Log level: `Level.debug` in dev — change to `Level.warning` in release builds

## Planned Integrations (not yet wired)
- **Crash reporting:** Firebase Crashlytics — add `firebase_crashlytics` when ready
- **Analytics:** Firebase Analytics or PostHog
- **Performance:** Firebase Performance Monitoring

Both Crashlytics and Analytics should initialise in `main()` before `runApp()`.
```

## Step 11: Documentation

Create `README.md`:
```markdown
# [App Name]

[![CI](https://github.com/[org]/[repo]/actions/workflows/ci.yml/badge.svg)](https://github.com/[org]/[repo]/actions/workflows/ci.yml)

[One-line description]

## Setup

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs
cp .env.example .env  # fill in values
flutter run
```

## Architecture

Feature-first structure under `lib/features/`. State: Riverpod. Navigation: go_router.
See `docs/architecture.md` for full details.

## Tests

```bash
flutter test
flutter test integration_test/  # requires device or emulator
```
```

Create `CHANGELOG.md`:
```markdown
# Changelog

All notable changes documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
Versioning: [Semantic Versioning](https://semver.org/)

## [Unreleased]
```

Create `docs/architecture.md`:
```markdown
# Architecture

## Tech Stack

| Layer | Technology |
|-------|-----------|
| State management | Riverpod (code-gen) |
| Navigation | go_router |
| HTTP | Dio |
| Local DB | TBD per project |

## Folder Structure

```
lib/
  app/          # Router, theme, app-level providers
  features/     # One folder per feature (data/presentation)
  shared/       # Shared widgets, utils, constants
```

See `docs/decisions/` for architecture decision records.
```

Create `docs/contributing.md`:
```markdown
# Contributing

## Branches

- `main` — production releases only
- `dev` — integration, all PRs target here
- `feature/*` — individual features

## Workflow

1. `git checkout -b feature/my-feature dev`
2. Commit with conventional commits format
3. Open PR targeting `dev` — CI must pass

## Commit Format

```
feat: add login screen
fix: correct token refresh
chore: bump dependencies
docs: update architecture.md
```

## Standards

- `dart format` before commit (enforced by CI)
- `flutter analyze` zero warnings (enforced by CI)
- New features require tests
```

Create `docs/release-process.md`:
```markdown
# Release Process

Use the `flutter-release` skill in Claude Code — it handles all steps automatically.

## Manual Steps

1. Update `pubspec.yaml` version: `X.Y.Z+N`
2. Update `CHANGELOG.md`: move Unreleased → [X.Y.Z] with date
3. Commit: `git commit -m "chore(release): bump version to X.Y.Z"`
4. Tag: `git tag -a vX.Y.Z -m "Release X.Y.Z"`
5. Push: `git push origin dev --tags`

GitHub Actions builds signed APK and creates GitHub Release on tag push.

## Versioning

`MAJOR.MINOR.PATCH+BUILD_NUMBER`
- BUILD_NUMBER increments on every release, never resets
```

```bash
mkdir -p docs/decisions
```

Create `docs/decisions/001-state-management.md`:
```markdown
# ADR 001: State Management — Riverpod

**Status:** Accepted

## Decision

Use Riverpod with code generation (`riverpod_generator`) for all state management.

## Rationale

- Type-safe, compile-time verified providers
- Code-gen removes boilerplate, enforces consistent patterns
- Active maintenance, 160 pub points
- BLoC considered and rejected: higher boilerplate for no benefit in this context

## Consequences

- `build_runner` must run after adding/modifying providers
- All providers use `@riverpod` annotation
- Global state is explicit — use `ProviderScope` overrides in tests
```

Create `docs/decisions/002-navigation.md`:
```markdown
# ADR 002: Navigation — go_router

**Status:** Accepted

## Decision

Use `go_router` for all navigation.

## Rationale

- Official Flutter team package
- Declarative, URL-based routing with deep link support
- Strong Riverpod integration via `RouterNotifier`

## Consequences

- All routes declared in `lib/app/router/app_router.dart`
- Deep links work on both platforms out of the box
```

## Step 12: Legal and Store

Ask user: MIT, Apache 2.0, or proprietary licence?

If **Apache 2.0**, create `LICENSE` using the standard Apache 2.0 licence text from https://www.apache.org/licenses/LICENSE-2.0.txt. Add a `NOTICE` file listing copyright holders and any required attributions if your project modifies third-party Apache-licensed code.

If **proprietary**, create `LICENSE` with:
```
Copyright [Year] [Name]. All rights reserved. Unauthorized copying, distribution, or modification is prohibited.
```

If **MIT**, create `LICENSE`:
```
MIT License

Copyright (c) [year] [name]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

Create `PRIVACY_POLICY.md`:
```markdown
# Privacy Policy

**Last updated:** [date]

## Data We Collect

[Describe what the app collects: location, camera, contacts, usage data, etc.]

## How We Use Data

[Explain purpose of each data type collected.]

## Third-Party Services

This app uses the following services which may collect data:
- [List SDKs: Firebase, Crashlytics, Analytics, etc. — only list what's actually used]

## Data Retention

[How long data is kept and deletion policy.]

## Contact

[contact email]
```

```bash
mkdir -p store/android store/ios
```

Create `store/android/listing.md`:
```markdown
# Play Store Listing

**Short description (80 chars max):**


**Full description (4000 chars max):**


**Keywords:**
```

Create `store/ios/listing.md`:
```markdown
# App Store Listing

**Name (30 chars max):**

**Subtitle (30 chars max):**

**Description (4000 chars max):**

**Keywords (100 chars max):**
```

## Step 13: Initial Commit

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs
# Scan for unfilled placeholders
grep -rn '\[.*\]' lib/ integration_test/ README.md pubspec.yaml 2>/dev/null | grep -v '\.g\.dart' && echo "WARNING: unfilled placeholders found — fill them before committing" || echo "No unfilled placeholders"
git add -A
git commit -m "chore: initial project setup"
```

If any placeholders are reported, fill them before proceeding to the commit step.

Verify CI config is valid:
```bash
grep "flutter analyze" .github/workflows/ci.yml
```
Expected: line containing `flutter analyze --fatal-infos`
