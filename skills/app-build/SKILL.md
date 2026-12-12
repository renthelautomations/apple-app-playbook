---
name: app-build
description: Phase 3 of building an Apple app. Turn the chosen design into a working app with an AI agent - choose the stack (SwiftUI or Expo), set up the project and Git, plan features, build in small validated steps, store data, keep secrets safe, add widgets, Live Activities and animation, and test on a real iPhone. Use when starting the code for an app, adding a feature, connecting a backend or AI API, or when builds and device testing are involved.
---

# App build

Goal: the core flow works on a real iPhone, data is saved, and everything is in Git.

## 1. Choose the stack

| Choose | When | Notes |
|---|---|---|
| **SwiftUI + SwiftData** (default) | iPhone/iPad/Mac only; best native feel; full access to widgets, Live Activities, Liquid Glass | Built in Xcode. Works with Xcode's agent tools and Apple's skills. |
| **Expo (React Native)** | Person knows JavaScript, or needs Android too | Native extras (widgets, Live Activities) still need Swift targets. See `references/expo-path.md`. |

Backend: none if data stays on device (SwiftData, optionally iCloud sync with CloudKit). Add a hosted backend (for example Supabase or Firebase) only for accounts, sharing between users, a web dashboard, or server-side AI calls. See `references/backend-and-data.md`.

## 2. Set up the project

1. Create the project (Xcode: App template, SwiftUI, SwiftData; or `npx create-expo-app`).
2. `git init`, a `.gitignore` that excludes secrets and build output, first commit.
3. `AGENTS.md` with 3–5 sentences: what the app is, who it's for, stack, how to build and test.
4. Copy the plan and design decisions into `docs/`.
5. Connect the agent to Xcode's MCP server if available (see `apple-app-playbook`).

## 3. Build in small, validated steps

For each feature:

1. **Plan:** what, what not, why, and how we'll know it works. Confirm with the person.
2. **Build the screen with sample data first,** check it in a SwiftUI preview or simulator, then wire real data and logic.
3. **Validate:** it compiles with no warnings you introduced, previews render, tests pass, and it runs on a simulator. Add a unit test for any logic with branches.
4. **Show the person** a screenshot or the running app, then **commit**.

Order of work: core action → data saved → navigation and remaining screens → settings → onboarding and paywall (`app-engagement`) → polish and animation.

Details: `references/agentic-workflow.md`.

## 4. Rules that prevent painful mistakes

- **Never put secret API keys in the app.** Anything in the app binary can be extracted. Call paid APIs (AI models, data providers) from your backend and send only results to the app. Keep local keys in `.env` files that Git ignores.
- **Digital purchases inside an iOS app use In-App Purchase** (StoreKit, or a service such as RevenueCat), not Stripe or PayPal, except where Apple's current rules allow otherwise. See `app-ship`.
- **Ask for permissions in context**, with a specific purpose string. See `app-design`.
- **Use system components first,** and Apple's patterns in `references/swiftui-patterns.md`.
- **Test on a real device** before shipping: camera, notifications, haptics, widgets, performance and Live Activities behave differently from the simulator.

## 5. Device testing

- **Native:** connect the iPhone, select your team under Signing & Capabilities with automatic signing, and run. A free Apple ID works for personal testing; the paid Apple Developer Program ($99/year) is needed for TestFlight, the App Store, and some capabilities.
- **Expo:** Expo Go for quick previews; a development build (EAS) for notifications, widgets, Live Activities, in-app purchases and custom native code.

## Feature guides

| Read | When |
|---|---|
| `references/agentic-workflow.md` | Planning, validating and reviewing agent work; Xcode tools |
| `references/swiftui-patterns.md` | SwiftUI code for undo, permissions, toolbars, adaptivity, hierarchy, feedback |
| `references/backend-and-data.md` | Saving data, accounts, sync, AI APIs, secrets |
| `references/live-activities-and-widgets.md` | Widgets, Live Activities, Dynamic Island |
| `references/expo-path.md` | Building with Expo / React Native |

## Done when

- [ ] Core action works end to end on a real iPhone.
- [ ] Data survives app restarts (and syncs, if promised).
- [ ] No secrets in the app or in Git.
- [ ] Tests cover the core logic; the app builds without new warnings.
- [ ] `app-design` review checklist passes for every screen.
- [ ] All work is committed.
