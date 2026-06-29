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

Examples:
- patch: `1.2.3+7` → `1.2.4+8`
- minor: `1.2.3+7` → `1.3.0+8`
- major: `1.2.3+7` → `2.0.0+8`

If `pubspec.yaml` has no `+BUILD` suffix (e.g. `version: 1.0.0`), treat it as `+0` — the new version becomes `1.0.0+1`, `1.1.0+1`, etc.

Keep track of two distinct values:
- **`MAJOR.MINOR.PATCH`** — the semver prefix (e.g. `1.2.4`). Used for git tags and CHANGELOG headers.
- **`MAJOR.MINOR.PATCH+BUILD_NUMBER`** — the full Flutter version string (e.g. `1.2.4+8`). Used only in `pubspec.yaml`.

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
# If prior tags exist:
git log $(git describe --tags --abbrev=0 2>/dev/null)..HEAD --oneline --no-merges

# If no prior tags (first release), use:
git log --oneline --no-merges
```

Check if prior tags exist first: `git tag --list`. If empty, this is the first release — use `git log --oneline --no-merges` to capture all commits.

Move the `## [Unreleased]` section to `## [X.Y.Z] - YYYY-MM-DD` using today's date. Populate with the commit log, grouped by type (feat, fix, chore, docs).

Example result:
```markdown
## [1.3.0] - 2026-06-30

### Added
- feat: offline mode for task list
- feat: push notification support

### Fixed
- fix: token refresh on 401
```

Group commits that have no conventional prefix (feat/fix/chore/docs) under a `### Other` heading. Omit `chore:` commits from the user-visible sections — they are not relevant to end users.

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

If this fails: STOP. Do not tag. Fix the build error, then commit the fix separately:
```bash
git add -A
git commit -m "fix: resolve build error before release"
```
Do not amend the version bump commit — keep the release history clean.

Expected: `Built build/app/outputs/flutter-apk/app-release.apk`

## Step 7: Create Annotated Tag

```bash
git tag -a v[MAJOR.MINOR.PATCH] -m "Release [MAJOR.MINOR.PATCH]"
```

Note: The build number (`+BUILD`) is Flutter-internal only — git tags use the bare semver string (e.g. `v1.2.4`, not `v1.2.4+8`).

Verify:
```bash
git describe --tags
```
Expected: `v[MAJOR.MINOR.PATCH]`

## Step 8: Push

Show the user what will be pushed and ask for confirmation:

> "About to push commit and tag `v[MAJOR.MINOR.PATCH]` to origin. This will trigger the GitHub Actions release workflow which builds a signed APK and creates a GitHub Release. Proceed?"

After confirmation:
```bash
git push origin dev
git push origin v[MAJOR.MINOR.PATCH]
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
