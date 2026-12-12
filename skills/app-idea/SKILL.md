---
name: app-idea
description: Phase 1 of building an Apple app. Turn an app idea into a validated, focused plan before any design or code - pick a niche, study competitors and their screen flows, define the one core action, list and cut features, and choose the one metric to move. Use when someone has an app idea, wants app ideas, asks "what should I build", or is about to start a new app.
---

# App idea and validation

Goal: leave this phase with a one-page plan the person believes in. No code yet.

## Steps

1. **Write the promise.** One sentence: "[App] helps [specific person] [do one thing] so they [outcome]." If it needs "and", it is two apps.
2. **Pick a focused niche.** Prefer one painful problem inside a bigger category over a general app. Examples: a water tracker instead of a habit tracker; receipt scanning instead of accounting. Boring, specific, painful problems are often the most profitable. See `references/finding-ideas.md`.
3. **Study 3–5 competitors.** For each: App Store listing, ratings and 1–2 star reviews, pricing, and the full screen flow (onboarding, home, paywall, settings). Use screen libraries such as Mobbin, or install the app and screen-record a full walkthrough. Record what they do well, what reviewers complain about, and the gap you will fill.
4. **Find the feeling and the moment.** What feeling makes someone open this app (bored, stressed, behind, curious)? When and where does that happen in their day? This shapes notifications, widgets and the home screen later.
5. **List every feature, then cut.** Write everything the app could do. Imagine real use (when, where, how it fits a routine). Then remove what isn't essential, rename what is unclear, and group what belongs together. The groups become the tabs or sections.
6. **Define the core action.** The one thing people do most (log a drink, scan a receipt, start a lesson). It must be reachable in one or two taps from launch.
7. **Pick one metric.** For example: day-7 retention, trial starts, or core actions per week. Every later design decision should move it.
8. **Choose the business model early.** Free, paid upfront, subscription, or freemium. It affects onboarding, the paywall and the backend. Digital features sold inside an iOS app use In-App Purchase.
9. **Write the plan.** Save it as `docs/plan.md` (template below) and a 3–5 sentence `AGENTS.md`. Ask the person to confirm before moving to `app-design`.

## Purpose check (every feature, now and later)

- What does this let a person do that matters to them?
- What does it cost them in time, attention, trust and privacy?
- What can be left out?

## `docs/plan.md` template

```markdown
# [App name]
Promise: [one sentence]
For: [specific person and situation]
Feeling / trigger: [what makes them open it, and when]
Core action: [one action, ≤2 taps]
Version 1 features: [3–5 bullets]
Not in version 1: [bullets]
Competitors: [name: what they do well / gap]
Business model: [free / paid / subscription + price idea]
One metric: [metric and target]
Stack: [SwiftUI + SwiftData, or Expo] — see app-build
```

## Check before moving on

- [ ] Promise fits in one sentence without "and".
- [ ] Competitors' flows and bad reviews studied.
- [ ] Core action is one or two taps.
- [ ] Version 1 has 3–5 features; the rest is written down as later.
- [ ] One metric chosen.
- [ ] Unique name checked in the App Store (no other app with the same name in the category).
