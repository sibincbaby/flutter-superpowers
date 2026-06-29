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

Flag as **maintenanceRisk: true** if last publish date is more than 12 months ago OR pub points < 80.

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
