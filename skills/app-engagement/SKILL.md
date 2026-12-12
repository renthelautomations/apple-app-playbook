---
name: app-engagement
description: Phase 4 of building an Apple app. Design onboarding, the first-session "aha" moment, notification and permission priming, paywalls and pricing, and healthy retention loops - without dark patterns that break user trust or App Review rules. Use when designing onboarding, sign-up, paywalls, subscriptions, free trials, streaks, notifications, empty states, or when an app has low retention or conversion.
---

# Onboarding, paywall and retention

Goal: new people reach the app's value fast, pay because it's worth it, and come back because it helps them. Engagement serves the person; it never tricks them.

## Onboarding

1. **Lead people to the aha moment** (the first time they feel the value: first drink logged, first receipt scanned). Measure how many steps it takes, then cut.
2. **Sell the outcome, not features.** Show the product in action; let people try the core action before sign-up when possible.
3. **Personalize with purpose.** Ask only questions whose answers change the experience, then show what the answers unlocked ("Your plan is ready: 8 glasses a day, reminders at 10, 1 and 4").
4. **Allow multiple goals** when people come for more than one reason.
5. **Ask for sign-up late,** after value, unless the app truly can't work without an account. Use Sign in with Apple.
6. **Prime permissions** with a custom screen explaining the benefit, then trigger the system prompt from a button tap.
7. **Long is fine if every screen earns its place.** Keep momentum with progress, animation and feedback; cut screens that do nothing for the person.
8. **Avoid empty first screens.** Pre-fill examples or a short checklist of first steps.

Some apps need almost no onboarding (the first action is the value). Then skip it.

## Healthy retention loop

From App Breakdown's six-step framework, used ethically:

| Step | Do | Don't |
|---|---|---|
| **Trigger** | Connect the app to a real need and moment; notifications that speak to that need, sent when it arises | "We miss you" spam |
| **Easy core action** | One tap, biggest button, in thumb reach; lower the bar for "done" | Bury the core action in menus |
| **Smart default** | Open on the next best action; sensible defaults for every choice | Choice overload |
| **Variety in rewards** | Mix progress, surprise and milestones so rewards stay meaningful | Gambling mechanics, loot boxes for kids |
| **No dead ends** | Empty search, end of list, finished task: suggest a useful next step | Infinite feeds designed to remove stopping points |
| **Stored value** | Progress, history and personalization that grow with use | Hold data hostage; always allow export and deletion |

Details: `references/retention.md`.

## Paywall and pricing

1. **A paywall is a flow, not a screen.** Sell the outcome first (often at the end of onboarding), then show the offer.
2. **Placements:** end of onboarding, when someone taps a premium feature, in settings, and (sparingly) a win-back offer.
3. **Keep it simple:** show two plans (usually yearly, highlighted, and monthly or weekly); put others behind "View all plans".
4. **Reduce risk honestly:** a trial timeline ("Today: full access. Day 5: reminder. Day 7: you're charged"), "Cancel anytime", and the price clearly per period.
5. **Use In-App Purchase** (StoreKit 2 or RevenueCat), include Restore Purchases, and link Terms and Privacy.
6. **Test radically different designs** (long form, video, comparison table, trial timeline) and measure trial starts, conversion, refunds and retention, not just taps.
7. **Simplest start:** a paid-upfront app or a single subscription. Add offers later.

Never: fake countdowns, spin-to-win wheels, hidden prices, confusing free-trial toggles, pre-checked upsells, or hard-to-cancel flows. They hurt trust and can get the app rejected.

Details: `references/onboarding-and-paywalls.md`.

## Check before moving on

- [ ] A new person reaches the aha moment in under a minute (or the shortest possible).
- [ ] Every onboarding question changes the experience.
- [ ] Permissions are primed and requested at the moment of use.
- [ ] Paywall shows price, period, trial terms and how to cancel; Restore Purchases works.
- [ ] Every dead end leads somewhere useful.
- [ ] Notifications are opt-in, useful, and easy to tune.
