# Code Quality Reviewer Prompt Template

Use this template when dispatching a code quality reviewer subagent.

**Purpose:** Verify implementation is well-built (clean, tested, maintainable)

**Only dispatch after spec compliance review passes.**

```
Task tool (general-purpose):
  Use template at requesting-code-review/code-reviewer.md

  DESCRIPTION: [task summary, from implementer's report]
  PLAN_OR_REQUIREMENTS: Task N from [plan-file]
  BASE_SHA: [commit before task]
  HEAD_SHA: [current commit]
```

**In addition to standard code quality concerns, the reviewer should check:**
- Does each file have one clear responsibility with a well-defined interface?
- Are units decomposed so they can be understood and tested independently?
- Is the implementation following the file structure from the plan?
- Did this implementation create new files that are already large, or significantly grow existing files? (Don't flag pre-existing file sizes — focus on what this change contributed.)

**Code reviewer returns:** Strengths, Issues (Critical/Important/Minor), Assessment

## Flutter-Specific Quality Checks

In addition to standard quality concerns, check:

**Widget rebuilds:**
- Is `StatefulWidget` used where `ConsumerWidget` + Riverpod provider suffices? **Only flag when** the widget has no `dispose()` override and manages no local lifecycle resources (AnimationController, FocusNode, TextEditingController, ScrollController). `StatefulWidget` is correct when managing these resources — Riverpod is not a replacement for widget lifecycle.
- Are `const` constructors used wherever possible?
- Are large widget trees broken into smaller `ConsumerWidget`s at natural re-render boundaries?

**Riverpod scope:**
- Are providers scoped correctly — feature-scoped providers not leaked globally?
- Is `ref.watch` used for reactive values, `ref.read` only in callbacks/actions?
- Are providers that should clean up when not listened using auto-dispose (the default in Riverpod 2.x)? Flag any provider using `ref.keepAlive()` where the keep-alive is not explicitly justified — auto-dispose is correct by default.

**Async correctness:**
- No `async` in `initState` — use `ref.listen` or post-frame callback
- No unawaited `Future`s — all `Future`s either `await`ed or explicitly `.ignore()`d with a comment
- `AsyncValue` used correctly — `.when()` handles loading, error, data states

**Resource disposal:**
- `TextEditingController`, `AnimationController`, `StreamSubscription` — all disposed in `dispose()` or via Riverpod `ref.onDispose`

**Platform isolation:**
- Platform-specific code (`dart:io` Platform checks, method channels) is behind `if (Platform.isAndroid)` — never assumed
- No hardcoded pixel values for platform-specific UI elements — use `MediaQuery` or `SafeArea`
