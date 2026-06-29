# flutter-superpowers Plugin Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers-extended-cc:subagent-driven-development (recommended) or superpowers-extended-cc:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Transform the forked superpowers plugin into a Flutter-first development lifecycle plugin with research-grounded planning, explicit Opus/Sonnet model routing, and a full project lifecycle from ideation to release.

**Architecture:** Four new skill files + three targeted modifications to existing skills. All planning agents run as Opus 4.8; all implementation sub-agents run as Sonnet 4.6; all quality reviewers run as Opus 4.8. A shared research agent prompt is the single source of truth for pub.dev + Context7 lookups used across multiple skills.

**Tech Stack:** Markdown skill files, Claude Code Agent tool model overrides, pub.dev MCP (`mcp__plugin_vgv-ai-flutter-plugin_dart__pub_dev_search`), Context7 MCP (`mcp__claude_ai_Context7__query-docs`, `mcp__claude_ai_Context7__resolve-library-id`), WebSearch.

**User decisions (already made):**
- Riverpod only — BLoC dropped
- Mobile targets only — Android and iOS
- Evaluate-first stack: read pubspec.yaml for existing projects, ask platforms for new
- Research mandatory before any planning — no training-data-only recommendations
- Opus 4.8 for planning + quality review; Sonnet 4.6 for implementation

---

## File Map

| File | Action | Responsibility |
|------|--------|---------------|
| `skills/shared/flutter-research-agent.md` | Create | Reusable prompt: pub.dev + Context7 + WebSearch lookups |
| `skills/flutter-ideate/SKILL.md` | Create | Idea intake, market research, feasibility report |
| `skills/flutter-setup/SKILL.md` | Create | Full production project scaffold (git, CI, quality, docs, legal) |
| `skills/flutter-release/SKILL.md` | Create | Version bump, changelog, signed build, git tag |
| `skills/brainstorming/SKILL.md` | Modify | Add mandatory research step + Opus model routing note |
| `skills/writing-plans/SKILL.md` | Modify | Add Opus model routing note + Flutter plan header |
| `skills/subagent-driven-development/SKILL.md` | Modify | Replace advisory model prose with explicit routing + Flutter quality checks |

---

### Task 1: Create shared flutter-research-agent prompt

**Goal:** A reusable sub-agent prompt at `skills/shared/flutter-research-agent.md` that any skill can dispatch to fetch current Flutter package data from pub.dev and Context7.

**Files:**
- Create: `skills/shared/flutter-research-agent.md`

**Acceptance Criteria:**
- [ ] File exists at `skills/shared/flutter-research-agent.md`
- [ ] Contains input contract: accepts package names or categories
- [ ] Instructs use of `mcp__plugin_vgv-ai-flutter-plugin_dart__pub_dev_search`
- [ ] Instructs use of `mcp__claude_ai_Context7__resolve-library-id` + `mcp__claude_ai_Context7__query-docs`
- [ ] Instructs use of WebSearch for packages not found via MCP
- [ ] Defines structured output schema with version, pubPoints, lastPublished, maintenanceRisk
- [ ] Flags packages not updated in 12+ months as maintenance risk

**Verify:** `grep -c "pub_dev_search\|Context7\|maintenanceRisk" skills/shared/flutter-research-agent.md` → output >= 3

**Steps:**

- [ ] **Step 1: Create the file**

```markdown
# Flutter Research Agent Prompt

Use this prompt when dispatching a research sub-agent to fetch current Flutter package information. This agent MUST be run before any package recommendation is made.

## Input

You will be given one or both of:
- `packages`: list of specific package names to research (e.g. `["riverpod", "go_router", "freezed"]`)
- `categories`: list of capability areas to find best packages for (e.g. `["state management", "navigation", "local database"]`)

## Your Job

For each package name or category given:

### 1. Search pub.dev

Use `mcp__plugin_vgv-ai-flutter-plugin_dart__pub_dev_search` to find the package.

For each result, record:
- Current stable version
- Pub points (out of 160)
- Popularity score
- Last publish date
- Dart 3 / Flutter 3 compatibility

Flag as **maintenance risk** if last publish date is more than 12 months ago OR pub points < 80.

### 2. Fetch current docs

Use `mcp__claude_ai_Context7__resolve-library-id` with the package name, then `mcp__claude_ai_Context7__query-docs` to get:
- Current recommended usage pattern
- Any breaking changes in recent major version
- Migration guide if applicable

If Context7 returns no result, use WebSearch with query `"[package name] flutter pub.dev changelog site:pub.dev OR site:github.com"`.

### 3. For categories (not specific packages)

Use `mcp__plugin_vgv-ai-flutter-plugin_dart__pub_dev_search` to search the category term. Evaluate top 3 results. Pick the one with highest pub points + active maintenance. Briefly note why the others were not chosen.

## Output Format

Return a JSON object with this exact shape:

```json
{
  "researched": [
    {
      "name": "riverpod",
      "version": "2.6.1",
      "pubPoints": 160,
      "popularity": 98,
      "lastPublished": "2024-11-12",
      "maintenanceRisk": false,
      "dart3Compatible": true,
      "currentPattern": "Use @riverpod annotation with riverpod_generator for code-gen approach. ProviderScope at app root.",
      "breakingChanges": "v2.0 dropped StateProvider in favour of NotifierProvider.",
      "notes": ""
    }
  ],
  "categoryPicks": [
    {
      "category": "local database",
      "chosen": "drift",
      "rejected": ["hive (no Dart 3 null safety)", "objectbox (commercial license for large apps)"],
      "reason": "Drift: 160 pub points, Dart 3, type-safe SQL, active maintenance."
    }
  ],
  "researchDate": "YYYY-MM-DD"
}
```

Return ONLY the JSON. No prose before or after.
```

- [ ] **Step 2: Verify**

```bash
grep -c "pub_dev_search\|Context7\|maintenanceRisk" skills/shared/flutter-research-agent.md
```
Expected: `3` or higher.

- [ ] **Step 3: Commit**

```bash
git add skills/shared/flutter-research-agent.md
git commit -m "feat: add flutter-research-agent shared prompt"
```

---

### Task 2: Create flutter-ideate skill

**Goal:** A new skill at `skills/flutter-ideate/SKILL.md` that runs before brainstorming — researches market landscape, existing apps, and technical feasibility, then presents a grounded report to the user.

**Files:**
- Create: `skills/flutter-ideate/SKILL.md`

**Acceptance Criteria:**
- [ ] Frontmatter with name and description present
- [ ] Step 1: idea intake (clarify core problem)
- [ ] Step 2: market research agent dispatched (Sonnet 4.6 + WebSearch)
- [ ] Step 3: package landscape agent dispatched (references flutter-research-agent)
- [ ] Step 4: Opus synthesis agent that consumes research output
- [ ] Step 5: technical feasibility report covering iOS/Android platform limits
- [ ] Step 6: present report to user before proceeding to brainstorming
- [ ] Explicit `model: sonnet` for research agents, `model: opus` for synthesis

**Verify:** `grep -c "model: opus\|model: sonnet\|feasibility\|flutter-research-agent" skills/flutter-ideate/SKILL.md` → output >= 4

**Steps:**

- [ ] **Step 1: Create the file**

```markdown
---
name: flutter-ideate
description: Use when a user describes a new app idea, feature idea, or project concept. Runs market research and feasibility analysis BEFORE brainstorming starts.
---

# Flutter Ideation — Research Before You Plan

Ground every new idea in reality. Before any architecture discussion, understand what already exists, what's unique, and what's technically impossible.

<HARD-GATE>
Do NOT invoke brainstorming until you have presented the feasibility report to the user and they have acknowledged it.
</HARD-GATE>

## Step 1: Idea Intake

Ask the user ONE question:

> "In one sentence, what problem does this solve for the user — what do they want to happen that doesn't happen today?"

Wait for their answer. Capture it as the **core problem statement**.

## Step 2: Market Research Agent

Dispatch a research sub-agent (model: sonnet) with WebSearch access:

```
Agent:
  model: sonnet
  prompt: |
    Research the following app idea: [core problem statement]

    Search for:
    1. Similar apps on the Google Play Store — search "site:play.google.com [keywords]" and note top 3 results (name, rating, download range, key features)
    2. Similar apps on the Apple App Store — search "site:apps.apple.com [keywords]"
    3. Open source alternatives on GitHub — search "github.com flutter [keywords]" or equivalent
    4. ProductHunt launches in this space — search "site:producthunt.com [keywords]"
    5. Any post-mortems or failure reports of similar apps — search "[keywords] startup failed" or "[keywords] app discontinued"

    Return a structured report:
    {
      "playStore": [{ "name": "", "rating": "", "downloads": "", "keyFeatures": [] }],
      "appStore": [{ "name": "", "rating": "", "keyFeatures": [] }],
      "openSource": [{ "repo": "", "stars": "", "lastCommit": "", "techStack": "" }],
      "productHunt": [{ "name": "", "tagline": "", "upvotes": "" }],
      "failureReports": [{ "name": "", "reasonFailed": "" }]
    }
```

## Step 3: Package Landscape Agent

Dispatch a research sub-agent (model: sonnet) using `skills/shared/flutter-research-agent.md`:

Identify 3-5 capability areas the idea requires (e.g. "real-time sync", "maps", "camera", "payments"). Research the best current Flutter package for each.

## Step 4: Opus Synthesis

Dispatch an Opus agent to synthesise the market and package research:

```
Agent:
  model: opus
  prompt: |
    You have received market research and package landscape data for this app idea:
    [core problem statement]

    Market research: [Step 2 output]
    Package research: [Step 3 output]

    Produce a structured synthesis:

    ## What Exists
    List existing solutions with honest assessment. Is this space crowded? Is there a dominant player?

    ## What's Unique
    What does the user's idea offer that existing solutions don't? Be specific — not "better UX" but "offline-first with conflict resolution that competitors lack".

    ## What's Been Tried and Failed
    From failure reports: why did similar attempts fail? Monetisation? Technical? Market timing?

    ## Key Flutter Packages Available
    List the best package per capability area. Note version and maintenance status from research data.

    Keep synthesis factual. Do not validate or encourage the idea — present reality.
```

## Step 5: Technical Feasibility Report

Dispatch an Opus agent to assess technical feasibility for Flutter/mobile:

```
Agent:
  model: opus
  prompt: |
    Assess technical feasibility on Flutter (Android + iOS) for this idea:
    [core problem statement]

    For each capability the idea requires, state clearly:

    **ACHIEVABLE in Flutter:**
    - [capability]: how, any relevant packages from research

    **REQUIRES NATIVE CODE (platform channel):**
    - [capability]: why Flutter alone is insufficient, estimated complexity (low/medium/high)

    **NOT POSSIBLE on iOS due to OS restrictions:**
    - [capability]: exact restriction (e.g. "iOS does not allow background Bluetooth scanning without entitlement", "iOS kills background processes after 30s")

    **NOT POSSIBLE on Android due to OS restrictions:**
    - [capability]: exact restriction

    **REQUIRES BACKEND SERVICE:**
    - [capability]: why client-side is insufficient

    **REQUIRES THIRD-PARTY API (not free):**
    - [capability]: which API, approximate cost model

    Be specific. Vague statements like "may have limitations" are not acceptable.
```

## Step 6: Present Report to User

Present the combined synthesis and feasibility report to the user in this format:

---
**Idea Research Report**

**What already exists:**
[from synthesis]

**What's unique about your idea:**
[from synthesis]

**What's failed before in this space:**
[from synthesis]

**Technical feasibility:**
[from feasibility report — use clear ACHIEVABLE / NATIVE REQUIRED / NOT POSSIBLE labels]

**Key Flutter packages available:**
[from package research]

---

Then ask:

> "Does this match your understanding? Any surprises? Ready to move into architecture planning?"

Wait for confirmation before invoking the `brainstorming` skill.
```

- [ ] **Step 2: Verify**

```bash
grep -c "model: opus\|model: sonnet\|feasibility\|flutter-research-agent" skills/flutter-ideate/SKILL.md
```
Expected: 4 or higher.

- [ ] **Step 3: Commit**

```bash
git add skills/flutter-ideate/SKILL.md
git commit -m "feat: add flutter-ideate skill for idea research and feasibility"
```

---

### Task 3: Create flutter-setup skill

**Goal:** A new skill at `skills/flutter-setup/SKILL.md` that scaffolds a production-ready Flutter project covering version control, code quality, CI/CD, testing, security, dependency hygiene, release pipeline, observability, documentation, and legal.

**Files:**
- Create: `skills/flutter-setup/SKILL.md`

**Acceptance Criteria:**
- [ ] Frontmatter with name and description
- [ ] Research step runs first (Sonnet agent using flutter-research-agent for current tool versions)
- [ ] All 11 setup categories covered: git, code quality, project structure, CI/CD, testing, security, dependencies, release pipeline, observability, docs, legal/store
- [ ] Each category produces real files with real content (no "add placeholder here")
- [ ] Final step: single initial commit `chore: initial project setup`
- [ ] Explicit `model: sonnet` for research, `model: opus` for tooling decisions

**Verify:** `grep -c "git init\|analysis_options\|GitHub Actions\|CHANGELOG\|PRIVACY" skills/flutter-setup/SKILL.md` → output >= 5

**Steps:**

- [ ] **Step 1: Create the file**

```markdown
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

Before generating any files, dispatch a Sonnet research agent using `skills/shared/flutter-research-agent.md` to fetch current versions of:

```
packages: [
  "very_good_analysis",
  "riverpod",
  "flutter_riverpod",
  "riverpod_generator",
  "go_router",
  "freezed",
  "json_serializable",
  "build_runner",
  "drift",
  "dio",
  "mocktail",
  "flutter_launcher_icons",
  "flutter_native_splash",
  "envied",
  "logger"
]
```

Store the research output. All version pins in generated files use these versions — never training-data versions.

Then dispatch an Opus agent to decide: given the project type confirmed in brainstorming (consumer app / internal tool / SDK), which optional packages are appropriate? Record decisions.

## Step 1: Flutter Create + .gitignore

Run:
```bash
flutter create . --org com.[company] --project-name [project_name] --platforms android,ios
```

Replace the generated `.gitignore` with the production version:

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

Add `.gitattributes`:
```
* text=auto
*.dart text eol=lf
*.yaml text eol=lf
```

## Step 2: analysis_options.yaml

Replace the generated `analysis_options.yaml`:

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

Add `very_good_analysis: [version from research]` to `dev_dependencies` in `pubspec.yaml`.

## Step 3: Project Structure

Create the feature-first folder layout:

```bash
mkdir -p lib/app lib/features lib/shared
mkdir -p lib/app/router lib/app/theme lib/app/providers
mkdir -p lib/shared/widgets lib/shared/utils lib/shared/constants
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
    routes: [
      // Add routes here
    ],
  );
}
```

Create `lib/app/theme/app_theme.dart`:
```dart
import 'package:flutter/material.dart';

class AppTheme {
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
class AppConstants {
  const AppConstants._();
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

Write final `pubspec.yaml` with all versions from Step 0 research:

```yaml
name: [project_name]
description: [one line from brainstorming]
version: 1.0.0+1
publish_to: none

environment:
  sdk: '>=3.3.0 <4.0.0'
  flutter: '>=3.19.0'

dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: [version]
  riverpod_annotation: [version]
  go_router: [version]
  freezed_annotation: [version]
  json_annotation: [version]
  dio: [version]
  logger: [version]
  envied: [version]

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: [version]
  very_good_analysis: [version]
  riverpod_generator: [version]
  build_runner: [version]
  freezed: [version]
  json_serializable: [version]
  envied_generator: [version]
  mocktail: [version]
  flutter_launcher_icons: [version]
  flutter_native_splash: [version]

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
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          channel: stable
          cache: true
      - run: flutter pub get
      - run: dart format --set-exit-if-changed .
      - run: flutter analyze --fatal-infos
      - run: flutter test --coverage
      - uses: codecov/codecov-action@v4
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
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          channel: stable
          cache: true
      - run: flutter pub get
      - run: flutter build apk --release
      - uses: actions/upload-artifact@v4
        with:
          name: android-release
          path: build/app/outputs/flutter-apk/app-release.apk

  create-release:
    needs: [build-android]
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v4
      - uses: softprops/action-gh-release@v2
        with:
          files: |
            build/app/outputs/flutter-apk/app-release.apk
          generate_release_notes: true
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

Create `test/helpers/` directory and `test/helpers/test_helpers.dart`:

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';

/// Wrap a widget in ProviderScope for testing
Widget buildTestWidget(Widget child, {List<Override> overrides = const []}) {
  return ProviderScope(
    overrides: overrides,
    child: MaterialApp(home: child),
  );
}
```

Create `test/helpers/mocks.dart`:
```dart
// Add mock declarations here as features are added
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
    // Add assertions here
  });
}
```

## Step 7: Security Setup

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
# Copy this file to .env and fill in values
# Never commit .env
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

Create `assets/icons/` directory with a README placeholder:
```
assets/
  icons/
    app_icon.png   ← Replace with actual 1024x1024 icon before first release
```

Update `flutter_launcher_icons` and `flutter_native_splash` config in `pubspec.yaml` (already added in Step 4).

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
  level: Level.debug, // Change to Level.warning in production
);
```

Create `docs/observability.md`:
```markdown
# Observability

## Current Setup
- Structured logging via `logger` package (`lib/shared/utils/logger.dart`)
- Log level: debug in dev, warning in production (change in logger.dart)

## Planned Integrations (not yet wired)
- **Crash reporting:** Firebase Crashlytics — add `firebase_crashlytics` when ready
- **Analytics:** Firebase Analytics or PostHog — decide based on data requirements
- **Performance:** Firebase Performance Monitoring

## Integration Points
Both Crashlytics and Analytics should be initialised in `main()` before `runApp()`.
```

## Step 11: Documentation

Create `README.md`:
```markdown
# [App Name]

[![CI](https://github.com/[org]/[repo]/actions/workflows/ci.yml/badge.svg)](https://github.com/[org]/[repo]/actions/workflows/ci.yml)

[One-line description from brainstorming]

## Setup

```bash
flutter pub get
flutter pub run build_runner build --delete-conflicting-outputs
cp .env.example .env  # fill in values
flutter run
```

## Architecture

Feature-first structure under `lib/features/`. State management via Riverpod. Navigation via go_router.

See `docs/architecture.md` for full details.

## Running Tests

```bash
flutter test
flutter test integration_test/  # requires device/emulator
```
```

Create `CHANGELOG.md`:
```markdown
# Changelog

All notable changes to this project will be documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
Versioning: [Semantic Versioning](https://semver.org/)

## [Unreleased]
```

Create `docs/architecture.md`:
```markdown
# Architecture

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| State management | Riverpod (code-gen) | [version] |
| Navigation | go_router | [version] |
| HTTP | Dio | [version] |
| Local DB | [from brainstorming decision] | [version] |

## Folder Structure

```
lib/
  app/          # Router, theme, app-level providers
  features/     # One folder per feature (data/domain/presentation)
  shared/       # Shared widgets, utils, constants
```

## Decision Records

See `docs/decisions/` for architecture decision records.
```

Create `docs/contributing.md`:
```markdown
# Contributing

## Branches

- `main` — production releases only
- `dev` — integration branch, all PRs target here
- `feature/*` — individual features

## Workflow

1. Branch from `dev`: `git checkout -b feature/my-feature dev`
2. Develop with frequent commits using conventional commit format
3. Open PR targeting `dev`
4. CI must pass before merge

## Commit Format

```
feat: add login screen
fix: correct token refresh logic
chore: bump dependencies
docs: update architecture.md
```

## Code Standards

- `dart format` before commit (enforced by CI)
- `flutter analyze` zero warnings (enforced by CI)
- New features require tests
```

Create `docs/release-process.md`:
```markdown
# Release Process

Use the `flutter-release` skill in Claude Code.

## Manual Steps (if not using skill)

1. Update version in `pubspec.yaml`: `version: X.Y.Z+N`
2. Update `CHANGELOG.md`: move Unreleased → [X.Y.Z] with date
3. Commit: `git commit -m "chore(release): bump version to X.Y.Z"`
4. Tag: `git tag -a vX.Y.Z -m "Release X.Y.Z"`
5. Push: `git push origin dev --tags`
6. GitHub Actions builds signed APK and creates GitHub Release

## Versioning

MAJOR.MINOR.PATCH+BUILD_NUMBER
- MAJOR: breaking change for users
- MINOR: new feature
- PATCH: bug fix
- BUILD_NUMBER: increment on every release (never reset)
```

Create `docs/decisions/001-state-management.md`:
```markdown
# ADR 001: State Management — Riverpod

**Date:** [today]
**Status:** Accepted

## Decision

Use Riverpod with code generation (`riverpod_generator`) for all state management.

## Rationale

- Type-safe, compile-time verified providers
- Code-gen approach removes boilerplate and enforces consistent patterns
- Active maintenance, 160 pub points, strong ecosystem
- BLoC considered and rejected: higher boilerplate, less concise for Riverpod's use case

## Consequences

- `build_runner` must run after adding/modifying providers
- All providers use `@riverpod` annotation
- Global state is explicit via `ProviderScope` overrides in tests
```

Create `docs/decisions/002-navigation.md`:
```markdown
# ADR 002: Navigation — go_router

**Date:** [today]
**Status:** Accepted

## Decision

Use `go_router` for all navigation.

## Rationale

- Official Flutter team package
- Declarative, URL-based routing compatible with deep links
- Strong integration with Riverpod via `RouterNotifier`

## Consequences

- All routes declared in `lib/app/router/app_router.dart`
- Deep links work on both platforms with no extra config
```

## Step 12: Legal and Store

Create `LICENSE` — ask user: MIT, Apache 2.0, or proprietary? Generate accordingly.

**MIT:**
```
MIT License

Copyright (c) [year] [user name]

Permission is hereby granted, free of charge, to any person obtaining a copy of this software...
[full MIT text]
```

Create `PRIVACY_POLICY.md`:
```markdown
# Privacy Policy

**Last updated:** [date]

## Data We Collect

[List what the app collects — location, camera, contacts, etc. Be specific.]

## How We Use Data

[Explain purpose of each data type collected.]

## Third-Party Services

This app uses the following third-party services which may collect data:
- [List SDKs: Firebase, Crashlytics, Analytics, etc.]

## Contact

[Your contact email]
```

Create store metadata directories:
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
flutter pub run build_runner build --delete-conflicting-outputs
git add -A
git commit -m "chore: initial project setup"
```

Confirm CI workflow parses correctly:
```bash
cat .github/workflows/ci.yml | grep "flutter analyze"
```
Expected: line containing `flutter analyze --fatal-infos`
```

- [ ] **Step 2: Verify**

```bash
grep -c "git init\|analysis_options\|GitHub Actions\|CHANGELOG\|PRIVACY\|flutter analyze\|Riverpod" skills/flutter-setup/SKILL.md
```
Expected: 7 or higher.

- [ ] **Step 3: Commit**

```bash
git add skills/flutter-setup/SKILL.md
git commit -m "feat: add flutter-setup skill for production project scaffold"
```

---

### Task 4: Create flutter-release skill

**Goal:** A new skill at `skills/flutter-release/SKILL.md` that handles version bump, changelog update, signed build check, git tag, and push in a single guided workflow.

**Files:**
- Create: `skills/flutter-release/SKILL.md`

**Acceptance Criteria:**
- [ ] Frontmatter with name and description
- [ ] Asks user: patch / minor / major
- [ ] Updates `pubspec.yaml` version and build number
- [ ] Updates `CHANGELOG.md` from `git log` since last tag
- [ ] Commits with conventional commit message
- [ ] Creates annotated git tag
- [ ] Runs `flutter build apk --release` to verify build passes locally
- [ ] Pushes commit + tag
- [ ] Adds new `[Unreleased]` section to CHANGELOG

**Verify:** `grep -c "pubspec.yaml\|CHANGELOG\|git tag\|flutter build apk\|Unreleased" skills/flutter-release/SKILL.md` → output >= 5

**Steps:**

- [ ] **Step 1: Create the file**

```markdown
---
name: flutter-release
description: Use when cutting a release. Handles version bump, changelog, signed build verification, git tag, and push.
---

# Flutter Release

<HARD-GATE>
Only run this on the `dev` branch after all features for the release are merged. Confirm with the user before pushing the tag.
</HARD-GATE>

## Step 1: Confirm Release Type

Ask the user:

> "What kind of release is this?"
> - **Patch** (x.y.Z) — bug fixes only
> - **Minor** (x.Y.0) — new features, backwards compatible
> - **Major** (X.0.0) — breaking changes for users

Wait for answer.

## Step 2: Calculate New Version

Read current version from `pubspec.yaml`:
```bash
grep "^version:" pubspec.yaml
```

Parse `MAJOR.MINOR.PATCH+BUILD`. Increment according to user's choice. Increment BUILD by 1 always.

Example: `1.2.3+7` + minor → `1.3.0+8`

## Step 3: Update pubspec.yaml

Edit `pubspec.yaml` — replace the version line:
```
version: [NEW_VERSION]+[NEW_BUILD]
```

Verify:
```bash
grep "^version:" pubspec.yaml
```

## Step 4: Update CHANGELOG.md

Get commit log since last tag:
```bash
git log $(git describe --tags --abbrev=0)..HEAD --oneline --no-merges
```

Move the `## [Unreleased]` section to `## [X.Y.Z] - YYYY-MM-DD` using today's date. Populate with the commit log, grouped by type (feat, fix, chore, docs).

Example result:
```markdown
## [1.3.0] - 2026-06-30

### Added
- feat: offline mode for task list
- feat: push notification support

### Fixed
- fix: token refresh on 401

## [Unreleased]
```

## Step 5: Commit

```bash
git add pubspec.yaml CHANGELOG.md
git commit -m "chore(release): bump version to [NEW_VERSION]"
```

## Step 6: Build Verification

Run a local release build to confirm it compiles before tagging:

```bash
flutter build apk --release
```

If this fails: STOP. Do not tag. Fix the build error first, amend the commit, then continue.

Expected: `Built build/app/outputs/flutter-apk/app-release.apk`

## Step 7: Create Annotated Tag

```bash
git tag -a v[NEW_VERSION] -m "Release [NEW_VERSION]"
```

Verify:
```bash
git describe --tags
```
Expected: `v[NEW_VERSION]`

## Step 8: Push

Show the user what will be pushed and ask for confirmation:

> "About to push commit and tag `v[NEW_VERSION]` to origin. This will trigger the GitHub Actions release workflow which builds a signed APK and creates a GitHub Release. Proceed?"

After confirmation:
```bash
git push origin dev
git push origin v[NEW_VERSION]
```

## Step 9: Start Next Cycle

Add new Unreleased section at the top of CHANGELOG.md:
```markdown
## [Unreleased]

## [X.Y.Z] - YYYY-MM-DD
...
```

Commit:
```bash
git add CHANGELOG.md
git commit -m "chore: start next development cycle"
git push origin dev
```
```

- [ ] **Step 2: Verify**

```bash
grep -c "pubspec.yaml\|CHANGELOG\|git tag\|flutter build apk\|Unreleased" skills/flutter-release/SKILL.md
```
Expected: 5 or higher.

- [ ] **Step 3: Commit**

```bash
git add skills/flutter-release/SKILL.md
git commit -m "feat: add flutter-release skill for version bump and release pipeline"
```

---

### Task 5: Modify brainstorming skill — research step + Opus routing

**Goal:** Add a mandatory Flutter research step at the top of `skills/brainstorming/SKILL.md`'s "Understanding the idea" section, and add an Opus model routing note for planning agents.

**Files:**
- Modify: `skills/brainstorming/SKILL.md`

**Acceptance Criteria:**
- [ ] New `## Flutter Research Step` section added before `## The Process`
- [ ] Research step reads `pubspec.yaml` if present (existing project) or asks platforms (new project)
- [ ] Research step dispatches Sonnet agent using `skills/shared/flutter-research-agent.md`
- [ ] New `## Model Routing` section added specifying Opus for planning
- [ ] Existing content unchanged except the two additions

**Verify:**
```bash
grep -c "flutter-research-agent\|model: opus\|pubspec.yaml" skills/brainstorming/SKILL.md
```
Expected: 3 or higher.

**Steps:**

- [ ] **Step 1: Find insertion point**

```bash
grep -n "## The Process" skills/brainstorming/SKILL.md
```
Note the line number. Insert new sections before that line.

- [ ] **Step 2: Add Flutter Research Step section**

Insert before `## The Process`:

```markdown
## Flutter Research Step

**This section applies to Flutter projects only.** If the project is not a Flutter project, skip to "The Process" below.

Before asking any clarifying questions about a Flutter project:

**For existing projects:**
1. Read `pubspec.yaml` — note current dependencies, SDK constraints, and existing architecture choices
2. Identify packages that may need upgrading or replacing

**For new projects:**
1. Ask: "What platforms are you targeting?" (Android / iOS / both)
2. Ask: "What is the minimum OS version you need to support?"

Then dispatch a research sub-agent (model: sonnet) using the prompt at `skills/shared/flutter-research-agent.md` with the package categories relevant to the feature being planned.

**Ground rule:** No package recommendation may be made from training data alone. Every package suggestion must come from the research agent's output — with version, pub points, and last publish date confirmed.

Pass the research output to all planning agents as context.

## Model Routing (Flutter Projects)

All brainstorming planning agents for Flutter projects MUST use:

```
model: opus
```

This applies to: approach proposal agents, architecture synthesis agents, design review agents. The research agent uses `model: sonnet` (fast lookup, not reasoning-heavy).

```

- [ ] **Step 3: Verify**

```bash
grep -c "flutter-research-agent\|model: opus\|pubspec.yaml" skills/brainstorming/SKILL.md
```
Expected: 3 or higher.

- [ ] **Step 4: Commit**

```bash
git add skills/brainstorming/SKILL.md
git commit -m "feat: add Flutter research step and Opus routing to brainstorming skill"
```

---

### Task 6: Modify writing-plans skill — Opus routing + Flutter plan header

**Goal:** Add an Opus model routing note and a Flutter-specific plan header template to `skills/writing-plans/SKILL.md`.

**Files:**
- Modify: `skills/writing-plans/SKILL.md`

**Acceptance Criteria:**
- [ ] `## Model Routing` section added specifying Opus for plan-writing agent
- [ ] Flutter plan header template added after the standard plan header section
- [ ] Flutter header includes: Flutter SDK version, Dart SDK, target platforms, key packages with versions, code-gen command, platform-specific notes field
- [ ] Existing content unchanged except additions

**Verify:**
```bash
grep -c "model: opus\|Flutter SDK\|build_runner\|platform-specific" skills/writing-plans/SKILL.md
```
Expected: 4 or higher.

**Steps:**

- [ ] **Step 1: Find insertion point for model routing**

```bash
grep -n "## Plan Document Header" skills/writing-plans/SKILL.md
```
Insert `## Model Routing` section before `## Plan Document Header`.

- [ ] **Step 2: Add Model Routing section**

```markdown
## Model Routing (Flutter Projects)

For Flutter projects, the plan-writing agent MUST be dispatched as:

```
model: opus
```

Opus writes the plan. The coordinator (this session) reviews it. Sonnet 4.6 implements tasks from the plan.

```

- [ ] **Step 3: Find insertion point for Flutter header**

```bash
grep -n "## Task Granularity" skills/writing-plans/SKILL.md
```
Insert Flutter header template after the standard `## Plan Document Header` section and before `## Task Granularity`.

- [ ] **Step 4: Add Flutter Plan Header Extension**

```markdown
## Flutter Plan Header Extension

For Flutter projects, append this block immediately after the standard header:

```markdown
**Flutter SDK:** >=3.x.x (confirm from research agent output)
**Dart SDK:** >=3.x.x
**Target platforms:** Android (minSdk [N]), iOS ([N].0+)
**Key packages:** (versions from flutter-research-agent — never from training data)
  - riverpod: [version]
  - go_router: [version]
  - [other packages as needed]
**Code generation:** `flutter pub run build_runner build --delete-conflicting-outputs`
**Platform notes:**
  - Android: [any AndroidManifest permissions, minSdk requirements]
  - iOS: [any Info.plist keys, entitlements, deployment target]
```

Each task in a Flutter plan must also specify:
- Whether `build_runner` must run after this task
- Any `pubspec.yaml` dependency additions with exact pinned versions from research
- Platform-specific file changes (AndroidManifest.xml, Info.plist)
```

- [ ] **Step 5: Verify**

```bash
grep -c "model: opus\|Flutter SDK\|build_runner\|platform-specific\|platform notes" skills/writing-plans/SKILL.md
```
Expected: 4 or higher.

- [ ] **Step 6: Commit**

```bash
git add skills/writing-plans/SKILL.md
git commit -m "feat: add Opus routing and Flutter header to writing-plans skill"
```

---

### Task 7: Modify subagent-driven-development — explicit model routing + Flutter quality checks

**Goal:** Replace the advisory model selection prose in `skills/subagent-driven-development/SKILL.md` with an explicit routing table, and append Flutter-specific checks to the implementer and quality reviewer prompt sections.

**Files:**
- Modify: `skills/subagent-driven-development/SKILL.md`

**Acceptance Criteria:**
- [ ] `## Model Selection` section replaced with explicit table: implementer→sonnet, spec-reviewer→sonnet, quality-reviewer→opus, final-reviewer→opus
- [ ] Flutter implementer requirements added: `flutter analyze` zero warnings, `flutter test` pass, `build_runner` if needed
- [ ] Flutter quality reviewer checks added: widget rebuild audit, Riverpod scope check, async correctness, dispose() check, platform isolation check
- [ ] References to `implementer-prompt.md` and `code-quality-reviewer-prompt.md` update instructions added

**Verify:**
```bash
grep -c "model: sonnet\|model: opus\|flutter analyze\|Riverpod\|dispose" skills/subagent-driven-development/SKILL.md
```
Expected: 5 or higher.

**Steps:**

- [ ] **Step 1: Find and replace Model Selection section**

```bash
grep -n "## Model Selection" skills/subagent-driven-development/SKILL.md
```

Replace the entire `## Model Selection` section (from that heading to the next `##`) with:

```markdown
## Model Routing (Explicit)

Use these exact model assignments — do not substitute:

| Role | Model | Rationale |
|------|-------|-----------|
| Implementer sub-agent | sonnet | Well-scoped task from Opus plan; mechanical execution |
| Spec reviewer sub-agent | sonnet | Pattern match: did code match the spec? |
| Code quality reviewer sub-agent | opus | Catches subtle anti-patterns requiring deep reasoning |
| Final reviewer sub-agent | opus | Cross-task integration issues require broad context |

When dispatching via the Agent tool, pass `model: sonnet` or `model: opus` explicitly.

```

- [ ] **Step 2: Add Flutter implementer requirements**

Append to `skills/subagent-driven-development/implementer-prompt.md` after the `## Your Job` section:

```markdown
## Flutter Requirements (apply to all Flutter tasks)

After completing implementation:

1. Run `flutter analyze` — zero warnings required. Fix all warnings before reporting DONE.
   ```bash
   flutter analyze
   ```
   Expected: `No issues found!`

2. Run `flutter test` — all tests must pass.
   ```bash
   flutter test
   ```

3. If task added or modified any `@riverpod` annotated class or method, run:
   ```bash
   flutter pub run build_runner build --delete-conflicting-outputs
   ```
   Then re-run `flutter analyze` and `flutter test`.

4. Do not pass `BuildContext` into non-widget classes (repositories, services, notifiers).

5. Riverpod providers must be scoped to the narrowest correct scope — do not use global providers for feature-local state.
```

- [ ] **Step 3: Add Flutter quality reviewer checks**

Append to `skills/subagent-driven-development/code-quality-reviewer-prompt.md` after the existing quality concerns:

```markdown
## Flutter-Specific Quality Checks

In addition to standard quality concerns, check:

**Widget rebuilds:**
- Is `StatefulWidget` used where `ConsumerWidget` + Riverpod provider suffices?
- Are `const` constructors used wherever possible?
- Are large widget trees broken into smaller `ConsumerWidget`s at natural re-render boundaries?

**Riverpod scope:**
- Are providers scoped correctly — feature-scoped providers not leaked globally?
- Is `ref.watch` used for reactive values, `ref.read` only in callbacks/actions?
- Are `AutoDisposeProvider`s used for providers that should clean up when not listened?

**Async correctness:**
- No `async` in `initState` — use `ref.listen` or post-frame callback
- No unawaited `Future`s — all `Future`s either `await`ed or explicitly `.ignore()`d with a comment
- `AsyncValue` used correctly — `.when()` handles loading, error, data states

**Resource disposal:**
- `TextEditingController`, `AnimationController`, `StreamSubscription` — all disposed in `dispose()` or via Riverpod `ref.onDispose`

**Platform isolation:**
- Platform-specific code (`dart:io` Platform checks, method channels) is behind `if (Platform.isAndroid)` — never assumed
- No hardcoded pixel values for platform-specific UI elements — use `MediaQuery` or `SafeArea`
```

- [ ] **Step 4: Verify**

```bash
grep -c "model: sonnet\|model: opus\|flutter analyze\|Riverpod\|dispose" skills/subagent-driven-development/SKILL.md
```
Expected: 5 or higher. Also check prompt files:
```bash
grep -c "flutter analyze" skills/subagent-driven-development/implementer-prompt.md
grep -c "Riverpod\|dispose" skills/subagent-driven-development/code-quality-reviewer-prompt.md
```
Each expected: 1 or higher.

- [ ] **Step 5: Commit**

```bash
git add skills/subagent-driven-development/SKILL.md skills/subagent-driven-development/implementer-prompt.md skills/subagent-driven-development/code-quality-reviewer-prompt.md
git commit -m "feat: add explicit model routing and Flutter quality checks to subagent skill"
```

---

### Task 8: Register new skills and push to remote

**Goal:** Verify all new skills are discoverable by the Claude Code plugin system, push all commits to the fork remote, and confirm the plugin is installable.

**Files:**
- Modify: `package.json` (version bump)

**Acceptance Criteria:**
- [ ] All 4 new skill files exist: `flutter-ideate/SKILL.md`, `flutter-setup/SKILL.md`, `flutter-release/SKILL.md`, `shared/flutter-research-agent.md`
- [ ] All 3 modified skills exist and contain new sections
- [ ] `git log --oneline` shows 8 feature commits since the spec commit
- [ ] `git push` to remote succeeds
- [ ] Plugin version bumped to `1.0.0` in `package.json`

**Verify:**
```bash
ls skills/flutter-ideate/SKILL.md skills/flutter-setup/SKILL.md skills/flutter-release/SKILL.md skills/shared/flutter-research-agent.md
git log --oneline | head -10
```
Expected: all 4 files exist; 8+ commits visible.

**Steps:**

- [ ] **Step 1: Verify all skill files present**

```bash
ls skills/flutter-ideate/SKILL.md skills/flutter-setup/SKILL.md skills/flutter-release/SKILL.md skills/shared/flutter-research-agent.md
```
Expected: all 4 paths print without error.

- [ ] **Step 2: Verify modifications**

```bash
grep -q "flutter-research-agent" skills/brainstorming/SKILL.md && echo "brainstorming OK"
grep -q "model: opus" skills/writing-plans/SKILL.md && echo "writing-plans OK"
grep -q "model: sonnet\|model: opus" skills/subagent-driven-development/SKILL.md && echo "subagent OK"
```
Expected: all three `OK` lines.

- [ ] **Step 3: Bump plugin version**

Edit `package.json` — change `"version": "5.5.0"` to `"version": "1.0.0"`:

```json
{
  "name": "flutter-superpowers",
  "version": "1.0.0",
  "type": "module",
  "main": ".opencode/plugins/superpowers.js"
}
```

Also update `"name"` from `"superpowers"` to `"flutter-superpowers"`.

- [ ] **Step 4: Commit version bump**

```bash
git add package.json
git commit -m "chore: rename plugin to flutter-superpowers and set version 1.0.0"
```

- [ ] **Step 5: Push to remote**

```bash
git push origin main
```
Expected: push succeeds, all commits appear on `https://github.com/sibincbaby/flutter-superpowers`.

- [ ] **Step 6: Verify git log**

```bash
git log --oneline | head -12
```
Expected: 9 commits visible (spec doc + 7 feature commits + version bump).
