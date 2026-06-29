# flutter-superpowers Plugin Design

**Date:** 2026-06-30
**Status:** Draft

## Overview

A fork of the superpowers plugin tailored for professional Flutter/Android development. Adds research-first planning, explicit model routing (Opus 4.8 for planning and review, Sonnet 4.6 for execution), a full project setup lifecycle, and a structured release pipeline. The plugin replaces guessing with grounded, current information at every phase.

## Goals

- Research before planning: no skill produces recommendations from training data alone
- Model routing: Opus where reasoning depth matters, Sonnet where execution speed matters
- Flutter-aware: state management (Riverpod), navigation (go_router), platform constraints, pub.dev packages
- Full lifecycle: idea → setup → implement → release, not just code generation
- Production-ready from day one: every project starts with CI, quality tooling, docs, and release pipeline

## Non-Goals

- BLoC support (dropped; Riverpod is the standard)
- Web or desktop targets (mobile-first: Android and iOS)
- Cross-framework support (Flutter only)

---

## Skill Map and Flow

```
User has idea / feature request
         ↓
[flutter-ideate]       Research similar apps, market landscape, technical feasibility
         ↓
[brainstorming]        Opus-powered architecture decisions, grounded by live research
         ↓
[writing-plans]        Opus-powered detailed implementation plan
         ↓
[flutter-setup]        One-time: full production-grade project scaffold
         ↓
[subagent-driven-dev]  Sonnet 4.6 implementers, Opus 4.8 reviewers
         ↓
[flutter-release]      Version bump, changelog, signed build, git tag
```

Shared utility: `skills/shared/flutter-research-agent.md` — reusable prompt for pub.dev, Context7, and web research. Used by multiple skills.

---

## Model Routing

| Role | Model | Rationale |
|------|-------|-----------|
| Idea research agent | Sonnet 4.6 | Web/pub.dev lookup, fast and cheap |
| Brainstorming planner | Opus 4.8 | Architecture decisions, trade-off reasoning |
| Plan writer | Opus 4.8 | Task decomposition quality sets execution ceiling |
| Implementation sub-agents | Sonnet 4.6 | Well-scoped tasks from Opus plan, mechanical execution |
| Per-task spec reviewer | Sonnet 4.6 | Pattern match: did code match the spec? |
| Per-task code quality reviewer | Opus 4.8 | Flutter anti-patterns, Riverpod scope, async misuse |
| Final reviewer | Opus 4.8 | Cross-task integration issues |

---

## Skill Specifications

### 1. `flutter-ideate` (new skill)

**Trigger:** User describes a new app, feature, or project idea.

**Purpose:** Ground the conversation in reality before any architecture discussion. Surfaces what exists, what's unique, what's impossible, and what's been tried before.

**Steps:**

1. **Idea intake** — Clarify the core user problem in one sentence. What does the user want to happen that doesn't happen today?
2. **Market research agent** (Sonnet 4.6 + WebSearch) — Search for:
   - Similar apps on Play Store and App Store
   - Open source alternatives on GitHub
   - ProductHunt launches in the same space
   - Articles or post-mortems from similar attempts
3. **Package landscape agent** (Sonnet 4.6 + pub.dev search + Context7) — Find Flutter packages that already solve parts of the problem. Check maintenance status, last publish date, pub points.
4. **Opus synthesis** — Consolidate research into a structured report:
   - What exists (with links)
   - What's unique about the user's idea
   - What has been tried and failed, and why
5. **Technical feasibility report** (Opus) — Explicitly state upfront:
   - What is definitely achievable in Flutter
   - What requires platform-specific native code (and the complexity cost)
   - What is not possible on iOS / Android due to OS restrictions (background execution, Bluetooth, notifications, file system access, etc.)
   - What requires third-party APIs or backend services
6. **Present report to user** before proceeding to brainstorming

**Output:** Structured feasibility report fed into brainstorming as context.

---

### 2. `brainstorming` (modified)

**Changes from upstream:**

1. **Mandatory research step added at the top:**
   - If existing project: read `pubspec.yaml`, extract current dependencies and SDK version
   - If new project: ask target platforms (Android / iOS / both) and minimum OS versions
   - Run `flutter-research-agent`: fetch current stable versions of candidate packages from pub.dev, get latest usage docs from Context7
   - Research output is passed as grounded context to all planning agents

2. **All planning agents spawned as Opus 4.8** — brainstorming conversations, approach proposals, architecture synthesis

3. **Flutter-specific design checklist** added to the design phase:
   - State management approach (default: Riverpod; document why if different)
   - Navigation strategy (default: go_router)
   - Data layer: local (Drift/Isar/Hive), remote (Dio + Retrofit), or both
   - Code generation tools needed (freezed, riverpod_generator, json_serializable)
   - Platform channel requirements (any native code needed?)
   - Dependency injection: Riverpod providers only; `injectable` is not used

4. **Modern approach evaluation** — before recommending any package, the research agent checks pub.dev for:
   - Current version and last publish date
   - Whether the package is actively maintained (issues, PRs)
   - Whether a newer, better-maintained alternative exists

**No other changes to upstream brainstorming flow.**

---

### 3. `writing-plans` (modified)

**Changes from upstream:**

1. **Plan-writing agent spawned as Opus 4.8**
2. **Plan header extended with Flutter fields:**
   ```
   Flutter SDK: >=3.x.x
   Dart SDK: >=3.x.x
   Target platforms: Android (minSdk 24), iOS (14.0+)
   Key packages: [name: version, ...]
   Code generation: flutter pub run build_runner build --delete-conflicting-outputs
   ```
3. **Each task includes:**
   - Exact file paths to create or modify
   - Any `pubspec.yaml` dependency additions with pinned versions
   - Platform-specific notes (AndroidManifest entries, Info.plist keys, entitlements)
   - Whether `build_runner` must run after this task

**No other changes to upstream writing-plans flow.**

---

### 4. `flutter-setup` (new skill)

**Trigger:** Invoked once after a new project is confirmed during brainstorming. Not invoked for existing projects.

**Purpose:** Turn a blank repo into a production-ready Flutter project that an experienced developer would not need to clean up.

**Research step first:** Before generating anything, a Sonnet agent queries Context7 and pub.dev for current best tools in each category. Opus selects from the research. Nothing is hardcoded to specific package versions.

**Setup categories:**

#### Version Control
- `git init` with Flutter `.gitignore` (covers build/, .dart_tool/, *.g.dart, keystore files, .env)
- `.gitattributes` for consistent line endings
- Conventional commits enforced via commit-msg hook
- Branch strategy documented: `main` (release), `dev` (integration), `feature/*` (work)
- GitHub PR template at `.github/pull_request_template.md`
- Issue templates (bug report, feature request) at `.github/ISSUE_TEMPLATE/`

#### Code Quality
- `analysis_options.yaml` with `very_good_analysis` (researched for current version)
- `dart format` + `dart analyze` enforced as pre-commit hook via `lefthook` or `husky` (researched for current Flutter-compatible option)
- Zero-warning policy: analysis options set to treat warnings as errors in CI

#### Project Structure
- Feature-first layout under `lib/`:
  ```
  lib/
    app/            # App-level: router, theme, providers
    features/       # One folder per feature
      [feature]/
        data/       # Repositories, data sources, models
        domain/     # Entities, use cases (if needed)
        presentation/ # Screens, widgets, providers
    shared/         # Shared widgets, utils, constants
  ```
- Barrel files at feature boundaries
- `lib/app/router.dart` — go_router setup skeleton
- `lib/app/theme.dart` — MaterialTheme with color scheme placeholder

#### CI/CD
- GitHub Actions workflows:
  - `ci.yml` — on PR: `dart analyze`, `dart format --set-exit-if-changed`, `flutter test`, build check
  - `release.yml` — on tag push (`v*`): build signed APK + IPA, create GitHub Release with artifacts
- Code coverage report uploaded to Codecov (if available) or stored as artifact
- Workflow files use pinned action versions (no `@latest`)

#### Testing Foundation
- `test/` mirroring `lib/` structure
- `mocktail` for mocking (researched; chosen over mockito for null-safety ergonomics)
- Golden test setup with `alchemist` or `golden_toolkit` (researched for current recommendation)
- Integration test folder at `integration_test/`
- Widget test example for the first screen

#### Security
- API keys via `--dart-define` or `envied` — decision made based on key count and rotation needs
- `ProGuard`/R8 rules skeleton at `android/app/proguard-rules.pro`
- `.gitignore` explicitly excludes: `*.keystore`, `*.jks`, `key.properties`, `.env`, `google-services.json`, `GoogleService-Info.plist`
- `key.properties.example` committed as template (without real values)
- Secret scanning: `gitleaks` config or GitHub secret scanning enabled

#### Dependency Management
- All `pubspec.yaml` versions pinned to exact versions found during research (not ranges)
- `dependabot.yml` configured for `pub` ecosystem — weekly PRs for dependency updates
- License compliance: `flutter pub deps` output checked, incompatible licenses flagged

#### Release Pipeline Prep
- `flutter_launcher_icons` configured with placeholder icon
- `flutter_native_splash` configured with placeholder splash
- `pubspec.yaml` version set to `1.0.0+1`
- Android: `build.gradle` with signing config skeleton referencing `key.properties`
- iOS: deployment target set, `Podfile` present

#### Observability Placeholders
- Structured logging via `logger` package with log level configuration
- Crashlytics and analytics integration points documented in `docs/observability.md` — not wired, but the decisions are recorded

#### Documentation
- `README.md` with: app description, architecture overview, setup instructions, CI badge, screenshots placeholder
- `CHANGELOG.md` with initial `## [Unreleased]` section following Keep a Changelog format
- `docs/architecture.md` — current tech stack decisions with rationale
- `docs/contributing.md` — setup, branch conventions, PR process
- `docs/release-process.md` — versioning strategy, how to cut a release
- `docs/decisions/` — ADR folder for architecture decision records
  - `001-state-management.md` pre-written with the Riverpod decision rationale
  - `002-navigation.md` pre-written with the go_router decision rationale

#### Legal / Store
- `LICENSE` file generated based on user's choice (MIT / Apache 2.0 / proprietary)
- `PRIVACY_POLICY.md` template covering: data collected, third-party SDKs, contact info — user fills in specifics
- Play Store metadata folder: `store/android/` — short description, full description, keywords placeholder
- App Store metadata folder: `store/ios/` — same

#### Initial Commit
- All of the above committed as a single initial commit: `chore: initial project setup`

---

### 5. `subagent-driven-development` (modified)

**Changes from upstream:**

Model routing made explicit (upstream has advisory prose only):

```
implementer agent     → model: sonnet
spec-reviewer agent   → model: sonnet
quality-reviewer agent → model: opus
final-reviewer agent  → model: opus
```

**Flutter-specific additions to implementer prompt:**
- Must run `flutter analyze` after changes; zero warnings required
- Must run `flutter test` after changes; all tests must pass
- If `build_runner` is needed for the task, run it before tests
- Riverpod providers must be scoped correctly (avoid global state where feature-scoped state is correct)
- No `BuildContext` passed into non-widget classes

**Flutter-specific additions to quality reviewer prompt:**
- Check for unnecessary widget rebuilds (StatefulWidget where StatelessWidget + provider suffices)
- Check Riverpod provider scoping (ProviderScope placement)
- Check `async`/`await` correctness — no unawaited futures, no `async` in `initState`
- Check `dispose()` called for controllers, subscriptions
- Check platform-specific code is behind platform checks, not assumed

---

### 6. `flutter-release` (new skill)

**Trigger:** User wants to cut a release.

**Steps:**

1. **Version bump** — ask: patch / minor / major. Update `version` in `pubspec.yaml` (both semver string and build number).
2. **Changelog update** — move `## [Unreleased]` entries to `## [x.y.z] - YYYY-MM-DD`. Auto-populate from `git log` since last tag using conventional commit messages.
3. **Commit** — `chore(release): bump version to x.y.z`
4. **Git tag** — `git tag -a vx.y.z -m "Release x.y.z"`
5. **Build check** — run `flutter build apk --release` and `flutter build ipa` locally to confirm builds pass before pushing
6. **Push** — push commit and tag; GitHub Actions `release.yml` handles signed build and GitHub Release creation
7. **Post-release** — add new `## [Unreleased]` section to `CHANGELOG.md`, commit as `chore: start next development cycle`

---

### 7. `flutter-research-agent` (new shared utility)

Located at `skills/shared/flutter-research-agent.md`.

**A reusable sub-agent prompt, not a user-facing skill.**

Used by: `flutter-ideate`, `brainstorming`, `flutter-setup`.

**What it does:**
- Given a list of package names or categories, queries pub.dev for current stable versions, pub points, popularity, last publish date
- Queries Context7 for current usage docs and migration guides
- Flags packages not updated in 12+ months as maintenance risk
- Returns structured output: `{ package, version, pubPoints, lastPublished, docsSnippet, maintenanceRisk }`

---

## Files to Create or Modify

| File | Action |
|------|--------|
| `skills/flutter-ideate/SKILL.md` | Create |
| `skills/flutter-setup/SKILL.md` | Create |
| `skills/flutter-release/SKILL.md` | Create |
| `skills/shared/flutter-research-agent.md` | Create |
| `skills/brainstorming/SKILL.md` | Modify (research step + Opus routing) |
| `skills/writing-plans/SKILL.md` | Modify (Opus routing + Flutter plan header) |
| `skills/subagent-driven-development/SKILL.md` | Modify (explicit model routing + Flutter quality checks) |
| `.claude-plugin` | Modify (register new skills) |

---

## Open Questions (resolved during design)

| Question | Decision |
|----------|----------|
| BLoC vs Riverpod | Riverpod only. BLoC dropped. |
| Stack flexibility | Evaluate-first: read pubspec.yaml for existing, ask platforms for new |
| Research currency | Mandatory research agent before any planning; no training-data-only recommendations |
| Model for per-task spec review | Sonnet 4.6 — spec compliance is pattern matching, not deep reasoning |
| Hardcoded package versions | No — research agent fetches current versions at plan time |
| Web/desktop targets | Out of scope; mobile only |
