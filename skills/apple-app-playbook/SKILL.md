---
name: apple-app-playbook
description: Start here for building an iOS, iPadOS or macOS app end to end with an AI agent, from idea to App Store to later updates. Routes to the right phase skill (app-idea, app-design, app-build, app-engagement, app-ship, app-grow) and sets the working rules for agentic development with Xcode, SwiftUI or Expo. Use when someone wants to build, plan, continue or improve an Apple app, especially a beginner or intermediate builder.
---

# Apple App Playbook

A step-by-step playbook for building an Apple app with an agent, from first idea to shipped app to the next update. It is written for beginner and intermediate builders: explain what you are doing in plain language, one step at a time, and teach the concept the first time it appears.

## The lifecycle

Find where the person is, then load that phase's skill. Most projects move through these in order and loop back to Build after each launch.

| Phase | Skill | Done when |
|---|---|---|
| 1. Idea and validation | `app-idea` | One-sentence promise, a target user, 3–5 competitors studied, a feature list cut to the core, one metric to move |
| 2. Design and prototype | `app-design` | Structure and navigation decided, 10 directions explored, one chosen, clickable prototype with realistic data |
| 3. Build | `app-build` | Core flow works on a real iPhone, data saved, tests pass, code in Git |
| 4. Onboarding, paywall, retention | `app-engagement` | First session reaches the "aha" moment fast; pricing and paywall are honest and tested |
| 5. Ship | `app-ship` | Build in TestFlight, listing complete, submitted for review |
| 6. Grow and update | `app-grow` | Metrics reviewed, real users watched, next version planned |

If the person is unsure where to start, ask what they have today (an idea, a design, code, a live app) and map it to a phase.

## Working rules for agentic development

These apply in every phase. They come from Apple's "Agentic coding practice" series and from builders who ship.

1. **Plan before building.** For any feature, write down: what it is, what it is not, why it matters, and how we will know it is done and correct. Ask the person multiple-choice questions to fill gaps instead of guessing. Get a go-ahead before building large pieces.
2. **Use Git from the first minute.** Commit after each working step with a clear message. Git is the undo button for agent work and a record of decisions. Never commit secrets.
3. **Keep changes reviewable.** Aim for changes about the size a person could review in one sitting. Split large work into steps.
4. **Remember the project in files, not in chat.** Keep `AGENTS.md` (or `CLAUDE.md`) to 3–5 sentences: what the app is, who it is for, and the stack. Keep plans and decisions in `docs/` as short Markdown files, and delete ones that no longer apply.
5. **Validate continuously.** Build often, render SwiftUI previews, run tests, and run the app on a simulator or device. Prefer guardrails that fail early: unit tests, types that make wrong states impossible, Swift concurrency checks.
6. **Stay connected to the result.** Show the person what changed (screenshots, a short summary, the diff) after each step. If you and the person start going back and forth on the same problem, stop: write a short notes file, start fresh, and re-plan.
7. **Name things precisely.** Use HIG names for UI (tab bar, toolbar, sheet, list, navigation stack) and consistent screen names, so feedback is unambiguous.
8. **Explain like a teacher.** When you add a database, API key, entitlement, certificate or build setting for the first time, explain in one or two sentences what it is and why it is needed.

## Work alongside Xcode and Apple's tools

This playbook covers process and product judgment. Use Apple's own tools for building and checking:

- **Xcode's MCP server** gives agents live diagnostics, builds, tests, SwiftUI preview rendering and documentation search. Turn it on in Xcode's settings, then connect your agent (for example `claude mcp add --transport stdio xcode -- xcrun mcpbridge`, or the equivalent for your tool). Check Apple's current documentation for the exact steps for your Xcode version.
- **Apple's agent skills** ship with Xcode (for example the App Resizability skill). Export them for your agent with `xcrun agent skills export --output-dir <your skills folder>` and use them for the platform-specific work they cover.
- **Simulator and device**: test on the iPhone models you support, including new form factors such as iPhone Duo.
- **Expo projects** use EAS Build for development builds and store builds; see `app-build`.

Prefer Apple's skill or documentation when it covers a task directly; use this playbook for the decisions around it.

## Defaults for beginners

- Native app: **SwiftUI + SwiftData**, built in Xcode, targeting the current iOS version minus one (check Apple's adoption numbers). Choose **Expo (React Native)** only if the person already knows JavaScript or needs Android too.
- Start with the iPhone only. Add iPad, Mac or widgets in a later version.
- One core action, done in one or two taps. Everything else waits.
- Ship a small version 1.0, then improve from real usage.
