---
name: flutter-ideate
description: Use when a user describes a new app idea, feature idea, or project concept. Runs market research and feasibility analysis BEFORE brainstorming starts.
---

# Flutter Ideation — Research Before You Plan

Ground every new idea in reality. Before any architecture discussion, understand what already exists, what's unique, and what's technically impossible.

<HARD-GATE>
Do NOT invoke brainstorming until you have presented the feasibility report and received user confirmation.
Do NOT make architectural suggestions, technology recommendations, or package choices inline — not even as observations.
All technical opinions belong in the Step 4 synthesis and Step 5 feasibility report, not in the coordinator's own responses.
</HARD-GATE>

## Step 1: Idea Intake

Ask the user ONE question:

> "In one sentence, what problem does this solve for the user — what do they want to happen that doesn't happen today?"

Wait for their answer. Capture it as the **core problem statement**.

## Step 2: Market Research Agent

Before dispatching: extract 2–4 noun phrases from the core problem statement that represent the domain and user action (e.g., 'task management', 'offline sync', 'team collaboration'). Use these as `[keywords]` in all search queries below.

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

Dispatch a research sub-agent (model: sonnet) using the prompt at `skills/shared/flutter-research-agent.md`.

Identify 3–5 capability areas the idea requires (e.g. "real-time sync", "maps", "camera", "payments"). Pass them as `categories` to the research agent. The agent returns the best current Flutter package per category with current version and maintenance status.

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
    List existing solutions with honest assessment. Is this space crowded? Is there a dominant player? Include a URL for each app, repo, or project listed.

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

    **REQUIRES BACKEND SERVICE:**
    - [capability]: why client-side is insufficient

    **REQUIRES THIRD-PARTY API (not free):**
    - [capability]: which API, approximate cost model

    **REQUIRES NATIVE CODE (platform channel):**
    - [capability]: why Flutter alone is insufficient, estimated complexity (low/medium/high)

    **NOT POSSIBLE on iOS due to OS restrictions:**
    - [capability]: exact restriction (e.g. "iOS does not allow background Bluetooth scanning without entitlement", "iOS kills background processes after 30s")

    **NOT POSSIBLE on Android due to OS restrictions:**
    - [capability]: exact restriction

    Be specific. Vague statements like "may have limitations" are not acceptable.
```

## Step 6: Present Report to User

Present the combined synthesis and feasibility report to the user in this format:

Present each section as 3–5 bullet points. Keep each bullet to one sentence. Compress from the full Opus output — do not paste it verbatim.

---
**Idea Research Report**

**What already exists:**
[from synthesis — include URL for each item]

**What's unique about your idea:**
[from synthesis]

**What's failed before in this space:**
[from synthesis]

**Technical feasibility:**
[preserve exact category headers from Step 5 — use all six]:
- ACHIEVABLE in Flutter: ...
- REQUIRES BACKEND SERVICE: ...
- REQUIRES THIRD-PARTY API: ...
- REQUIRES NATIVE CODE: ...
- NOT POSSIBLE on iOS: ...
- NOT POSSIBLE on Android: ...
[omit any category where nothing applies]

**Key Flutter packages available:**
[from package research]

---

Then ask:

> "Any surprises in this report — and are you ready to move into architecture planning?"

Wait for confirmation before invoking the `brainstorming` skill.
